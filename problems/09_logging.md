# 9. ロギング・可観測性

> **インフラ視点の補足**  
> Fluentd/Fluent Bit、Prometheus、Grafanaなどで監視基盤を構築したことがあれば、「何を計測するか」の感覚はあるはずです。バックエンド開発では「アプリ側が何を出力するか」を設計します。アプリが適切なログ・メトリクスを出さなければ、どんな監視基盤があっても機能しません。

---

### 問題 9-1: 構造化ログの基本

**問題：** JSON形式の構造化ログを出力してください。リクエストIDやユーザーIDなどのコンテキスト情報を含めること。

<details>
<summary>解答</summary>

**Python**
```python
import logging
import json
import sys
from contextvars import ContextVar

request_id_var: ContextVar[str] = ContextVar("request_id", default="")

class JSONFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        log_data = {
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "message": record.getMessage(),
            "logger": record.name,
            "request_id": request_id_var.get(),
        }
        if record.exc_info:
            log_data["exception"] = self.formatException(record.exc_info)
        return json.dumps(log_data, ensure_ascii=False)

handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JSONFormatter())
logging.basicConfig(handlers=[handler], level=logging.INFO)

logger = logging.getLogger("myapp")
request_id_var.set("req-abc-123")
logger.info("リクエスト処理開始")
```

**Go**
```go
package main

import (
    "log/slog"
    "os"
)

func setupLogger() {
    slog.SetDefault(slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
        Level: slog.LevelInfo,
    })))
}

func main() {
    setupLogger()

    slog.Info("リクエスト処理開始",
        "request_id", "req-abc-123",
        "user_id", "user-1",
        "method", "GET",
        "path", "/servers",
    )

    logger := slog.With("service", "server-api", "version", "1.0.0")
    logger.Error("DBエラー",
        "error", "connection refused",
        "query", "SELECT * FROM servers",
    )
}
```

**出力例（JSON）**
```json
{"time":"2026-05-29T10:00:00Z","level":"INFO","msg":"リクエスト処理開始","request_id":"req-abc-123","user_id":"user-1"}
```

**ポイント：**
- JSON構造化ログはFluentd/Loki/CloudWatchなどで簡単にパース・検索できる
- `request_id` を全ログに含めると1リクエストの流れを追跡できる（分散トレーシングの第一歩）
- Go 1.21+ の `log/slog` は公式の構造化ログライブラリ — 外部依存不要

</details>

---

### 問題 9-2: ログレベルの使い分け

**問題：** 以下の状況で適切なログレベルを使い分けてください。
- DBクエリの実行（開発時のみ確認したい）
- リクエストの受信・レスポンスの送信
- バリデーションエラー（ユーザーの入力ミス）
- DB接続エラー（システム障害）
- サーバー起動成功

<details>
<summary>解答</summary>

**Python**
```python
import logging

logger = logging.getLogger("myapp")

# DEBUG: 開発時のみ確認する詳細情報
logger.debug("SQL: SELECT * FROM servers WHERE id = %s", server_id)

# INFO: 通常の運用で記録する情報
logger.info("Request: GET /servers/%s from %s", server_id, client_ip)
logger.info("Server started on :8080")

# WARNING: 問題ではないが注意が必要な状況
logger.warning("Validation error: invalid ip_address '%s' from user %s", ip, user_id)
logger.warning("Deprecated API endpoint /v1/servers accessed")

# ERROR: 処理は継続できるが、修正が必要なエラー
logger.error("DB connection failed, retrying... (attempt %d/3)", attempt,
             exc_info=True)  # スタックトレース付き

# CRITICAL: システムが継続不可能な致命的エラー
logger.critical("Failed to start server: port 8080 already in use")
```

**Go**
```go
import "log/slog"

// DEBUG
slog.Debug("SQL executed", "query", "SELECT * FROM servers", "duration_ms", 5)

// INFO
slog.Info("request received", "method", "GET", "path", "/servers/1", "ip", clientIP)
slog.Info("server started", "addr", ":8080")

// WARN
slog.Warn("validation error", "field", "ip_address", "value", ip, "user_id", userID)
slog.Warn("deprecated endpoint accessed", "path", "/v1/servers")

// ERROR
slog.Error("db connection failed", "error", err, "attempt", attempt)

// CRITICAL相当（Goにはない — ERRORの後 os.Exit(1) で代替）
slog.Error("failed to start server", "error", err)
os.Exit(1)
```

**ポイント：**
- DEBUG は本番では無効化（ログ量が多く、秘密情報が含まれる場合がある）
- WARNING は「今は動いているが監視すべき」— アラートは不要だがダッシュボードに表示
- ERROR 以上はアラートを飛ばすことが多い

</details>

---

### 問題 9-3: リクエストコンテキストのログへの伝播

**問題：** FastAPI/GoのHTTPミドルウェアで `request_id` を生成し、そのリクエストを処理するすべてのログに自動的に `request_id` が含まれるようにしてください。

<details>
<summary>解答</summary>

**Python（contextvars を使う）**
```python
import uuid
import logging
from contextvars import ContextVar
from fastapi import FastAPI, Request, Response

app = FastAPI()
request_id_var: ContextVar[str] = ContextVar("request_id", default="")

class ContextFilter(logging.Filter):
    def filter(self, record: logging.LogRecord) -> bool:
        record.request_id = request_id_var.get()
        return True

# 全ロガーにコンテキストフィルターを追加
logging.getLogger().addFilter(ContextFilter())

@app.middleware("http")
async def set_request_id(request: Request, call_next):
    request_id = str(uuid.uuid4())
    request_id_var.set(request_id)  # コンテキスト変数にセット
    response: Response = await call_next(request)
    response.headers["X-Request-ID"] = request_id
    return response

logger = logging.getLogger("myapp.service")

@app.get("/servers/{server_id}")
def get_server(server_id: str):
    logger.info("サーバー取得", extra={"server_id": server_id})
    # → ログに request_id が自動で含まれる
```

**Go（slog.Logger + context）**
```go
package main

import (
    "context"
    "log/slog"
    "net/http"

    "github.com/google/uuid"
)

type loggerKey struct{}

func requestLogger(ctx context.Context) *slog.Logger {
    if l, ok := ctx.Value(loggerKey{}).(*slog.Logger); ok {
        return l
    }
    return slog.Default()
}

func loggerMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        requestID := uuid.NewString()

        // request_id 付きロガーをコンテキストに格納
        logger := slog.With("request_id", requestID)
        ctx := context.WithValue(r.Context(), loggerKey{}, logger)

        w.Header().Set("X-Request-ID", requestID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

func getServerHandler(w http.ResponseWriter, r *http.Request) {
    log := requestLogger(r.Context())
    id := r.PathValue("id")

    // → request_id が自動で含まれる
    log.Info("サーバー取得", "server_id", id)
}
```

**ポイント：**
- `contextvars`（Python）や `context.Value`（Go）でリクエストスコープの値を伝播させる
- ロガーを毎回引数で渡すのは煩雑 — context に格納して取り出すパターンが便利
- **インフラ比喩：** Nginx の `$request_id` が access_log に自動で入るのと同じ効果

</details>

---

### 問題 9-4: エラーのスタックトレース

**問題：** エラーが発生したときに、どの関数を経由して発生したかを追跡できるスタックトレースをログに出力してください。

<details>
<summary>解答</summary>

**Python**
```python
import logging
import traceback

logger = logging.getLogger(__name__)

def process_request(server_id: str):
    try:
        result = get_server_from_db(server_id)
        return result
    except Exception as e:
        # exc_info=True でスタックトレースを自動付与
        logger.error("サーバー取得に失敗", exc_info=True)
        raise

def get_server_from_db(server_id: str):
    raise ConnectionError("DB connection refused")

# ログ出力例:
# ERROR:myapp:サーバー取得に失敗
# Traceback (most recent call last):
#   File "app.py", line 8, in process_request
#     result = get_server_from_db(server_id)
#   File "app.py", line 15, in get_server_from_db
#     raise ConnectionError("DB connection refused")
# ConnectionError: DB connection refused
```

**Go（errors.As + カスタムエラー）**
```go
package main

import (
    "fmt"
    "log/slog"
    "runtime/debug"
)

// Goは標準でスタックトレースを持たない
// panicのrecoveryではdebug.Stack()で取得できる

func safeHandler(w http.ResponseWriter, r *http.Request) {
    defer func() {
        if rec := recover(); rec != nil {
            slog.Error("panic occurred",
                "panic", rec,
                "stack", string(debug.Stack()),
            )
            http.Error(w, "Internal Server Error", http.StatusInternalServerError)
        }
    }()
    // 通常のhandler処理...
}

// エラーチェーンでコンテキストを積み上げる（Go的なスタックトレース）
func processRequest(serverID string) error {
    if err := getServerFromDB(serverID); err != nil {
        return fmt.Errorf("processRequest: %w", err) // コンテキストを追加
    }
    return nil
}

func getServerFromDB(id string) error {
    return fmt.Errorf("getServerFromDB: %w", fmt.Errorf("connection refused"))
}

// エラー出力:
// processRequest: getServerFromDB: connection refused
```

**ポイント：**
- Python の `exc_info=True` は必ずセットする癖をつける — スタックトレースなしでは原因調査が困難
- Go は `%w` で積み上げたエラーチェーンがスタックトレースの代替になる
- **本番では** `sentry` などのエラートラッキングサービスに連携するとより詳細な情報を取れる

</details>

---

### 問題 9-5: メトリクス（Prometheus）

**問題：** アプリのHTTPリクエスト数・レイテンシ・エラーレートをPrometheusメトリクスとして公開してください。

<details>
<summary>解答</summary>

**Python（prometheus-client）**
```python
# pip install prometheus-client
from prometheus_client import Counter, Histogram, generate_latest, CONTENT_TYPE_LATEST
from fastapi import FastAPI, Request, Response
import time

app = FastAPI()

# メトリクスの定義
REQUEST_COUNT = Counter(
    "http_requests_total",
    "HTTPリクエストの総数",
    ["method", "path", "status_code"],
)
REQUEST_DURATION = Histogram(
    "http_request_duration_seconds",
    "HTTPリクエストの処理時間",
    ["method", "path"],
    buckets=[0.01, 0.05, 0.1, 0.5, 1.0, 5.0],
)

@app.middleware("http")
async def metrics_middleware(request: Request, call_next):
    start = time.time()
    response = await call_next(request)
    duration = time.time() - start

    REQUEST_COUNT.labels(
        method=request.method,
        path=request.url.path,
        status_code=response.status_code,
    ).inc()

    REQUEST_DURATION.labels(
        method=request.method,
        path=request.url.path,
    ).observe(duration)

    return response

@app.get("/metrics")
def metrics():
    return Response(generate_latest(), media_type=CONTENT_TYPE_LATEST)
```

**Go（prometheus/client_golang）**
```go
package main

import (
    "net/http"
    "time"

    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
    requestCount = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "HTTPリクエストの総数",
        },
        []string{"method", "path", "status"},
    )
    requestDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTPリクエストの処理時間",
            Buckets: []float64{0.01, 0.05, 0.1, 0.5, 1.0, 5.0},
        },
        []string{"method", "path"},
    )
)

func init() {
    prometheus.MustRegister(requestCount, requestDuration)
}

func metricsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        rw := &wrappedWriter{ResponseWriter: w, statusCode: http.StatusOK}
        next.ServeHTTP(rw, r)

        requestCount.WithLabelValues(
            r.Method, r.URL.Path, fmt.Sprintf("%d", rw.statusCode),
        ).Inc()
        requestDuration.WithLabelValues(r.Method, r.URL.Path).
            Observe(time.Since(start).Seconds())
    })
}

func main() {
    mux := http.NewServeMux()
    mux.Handle("/metrics", promhttp.Handler())
    // ... 他のハンドラ
    http.ListenAndServe(":8080", metricsMiddleware(mux))
}
```

**ポイント：**
- Counter（増え続ける数）、Gauge（上下する数）、Histogram（分布）の使い分けを覚える
- エラーレートは `sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))` で計算
- **インフラ比喩：** node_exporter がOSのメトリクスを出すように、アプリも自分のメトリクスを出す

</details>

---

### 問題 9-6: 分散トレーシング（OpenTelemetry）

**問題：** OpenTelemetryを使ったトレーシングを導入し、HTTPリクエストからDB呼び出しまでの処理を一連のスパンとして記録してください。

<details>
<summary>解答</summary>

**Python（opentelemetry-sdk）**
```python
# pip install opentelemetry-sdk opentelemetry-instrumentation-fastapi
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import ConsoleSpanExporter, BatchSpanProcessor
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from fastapi import FastAPI

# トレーサーの設定
provider = TracerProvider()
provider.add_span_processor(BatchSpanProcessor(ConsoleSpanExporter()))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("myapp")

app = FastAPI()
FastAPIInstrumentor.instrument_app(app)  # 自動インストルメンテーション

@app.get("/servers/{server_id}")
def get_server(server_id: str):
    with tracer.start_as_current_span("get_server") as span:
        span.set_attribute("server.id", server_id)

        with tracer.start_as_current_span("db.query") as db_span:
            db_span.set_attribute("db.statement", f"SELECT * FROM servers WHERE id = '{server_id}'")
            # DB処理...
            result = {"id": server_id, "name": "web-01"}

        return result
```

**Go**
```go
// go get go.opentelemetry.io/otel
import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/trace"
)

var tracer = otel.Tracer("myapp")

func getServerHandler(w http.ResponseWriter, r *http.Request) {
    ctx, span := tracer.Start(r.Context(), "getServer")
    defer span.End()

    id := r.PathValue("id")
    span.SetAttributes(attribute.String("server.id", id))

    server, err := fetchFromDB(ctx, id) // context を伝播させる
    if err != nil {
        span.RecordError(err)
        span.SetStatus(codes.Error, err.Error())
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    respond(w, http.StatusOK, server)
}

func fetchFromDB(ctx context.Context, id string) (*Server, error) {
    _, span := tracer.Start(ctx, "db.query")
    defer span.End()
    span.SetAttributes(attribute.String("db.statement", "SELECT * FROM servers WHERE id = $1"))
    // DB処理...
    return &Server{ID: id, Name: "web-01"}, nil
}
```

**ポイント：**
- スパンは「処理の単位」— HTTPリクエスト → サービス呼び出し → DB呼び出しの階層になる
- `context` を通じてスパンが伝播する — 関数間で `ctx` を渡し続けることが重要
- Jaeger / Zipkin / Datadog にエクスポートして可視化できる
- **インフラ比喩：** traceroute がネットワークの経路を可視化するように、OTelがアプリの処理経路を可視化する

</details>
