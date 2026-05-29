# 3. REST API 設計・実装

> **インフラ視点の補足**  
> NginxやHAProxyでリバースプロキシを設定したことがあれば「エンドポイントにリクエストが来てレスポンスを返す」流れはイメージできるはずです。バックエンド開発ではその「中身」— ルーティング、リクエスト解析、ビジネスロジック、レスポンス生成 — を実装します。

---

### 問題 3-1: 基本的なHTTPサーバーの起動

**問題：** `GET /health` でステータス200と `{"status": "ok", "version": "1.0.0"}` を返すサーバーを起動してください。

<details>
<summary>解答</summary>

**Python（FastAPI）**
```python
# pip install fastapi uvicorn
from fastapi import FastAPI

app = FastAPI()

@app.get("/health")
def health_check():
    return {"status": "ok", "version": "1.0.0"}

# 起動: uvicorn main:app --host 0.0.0.0 --port 8080
```

**Go（net/http 標準ライブラリ）**
```go
package main

import (
    "encoding/json"
    "net/http"
)

func healthHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{
        "status":  "ok",
        "version": "1.0.0",
    })
}

func main() {
    http.HandleFunc("/health", healthHandler)
    http.ListenAndServe(":8080", nil)
}
// 起動: go run main.go
```

**ポイント：**
- Python/FastAPI はデコレーターで直感的にルーティングを定義できる
- Go の標準ライブラリだけでHTTPサーバーが立てられる（外部依存ゼロ）
- **インフラ比喩：** `http.ListenAndServe` は `nginx` の `listen 8080;` に相当

</details>

---

### 問題 3-2: パスパラメータとクエリパラメータ

**問題：** 以下の2つのエンドポイントを実装してください。
- `GET /servers/{id}` — IDでサーバーを取得
- `GET /servers?port=80&running=true` — フィルタリングして一覧取得

<details>
<summary>解答</summary>

**Python（FastAPI）**
```python
from fastapi import FastAPI, HTTPException, Query
from pydantic import BaseModel
from typing import Optional

app = FastAPI()

class Server(BaseModel):
    id: str
    name: str
    port: int
    is_running: bool

db = {
    "1": Server(id="1", name="web-01", port=80, is_running=True),
    "2": Server(id="2", name="db-01",  port=5432, is_running=False),
    "3": Server(id="3", name="api-01", port=80,   is_running=True),
}

# パスパラメータ
@app.get("/servers/{server_id}")
def get_server(server_id: str) -> Server:
    if server_id not in db:
        raise HTTPException(status_code=404, detail="Server not found")
    return db[server_id]

# クエリパラメータ（任意）
@app.get("/servers")
def list_servers(
    port: Optional[int] = Query(None, description="ポート番号でフィルタ"),
    running: Optional[bool] = Query(None, description="稼働中かどうかでフィルタ"),
) -> list[Server]:
    servers = list(db.values())
    if port is not None:
        servers = [s for s in servers if s.port == port]
    if running is not None:
        servers = [s for s in servers if s.is_running == running]
    return servers
```

**Go**
```go
package main

import (
    "encoding/json"
    "net/http"
    "strconv"
    "strings"
)

type Server struct {
    ID        string `json:"id"`
    Name      string `json:"name"`
    Port      int    `json:"port"`
    IsRunning bool   `json:"is_running"`
}

var db = map[string]Server{
    "1": {"1", "web-01", 80, true},
    "2": {"2", "db-01", 5432, false},
    "3": {"3", "api-01", 80, true},
}

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("GET /servers/{id}", getServer)
    mux.HandleFunc("GET /servers", listServers)
    http.ListenAndServe(":8080", mux)
}

func getServer(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id") // Go 1.22+
    s, ok := db[id]
    if !ok {
        http.Error(w, `{"error":"not found"}`, http.StatusNotFound)
        return
    }
    respond(w, http.StatusOK, s)
}

func listServers(w http.ResponseWriter, r *http.Request) {
    q := r.URL.Query()
    portStr := q.Get("port")
    runningStr := q.Get("running")

    var result []Server
    for _, s := range db {
        if portStr != "" {
            port, _ := strconv.Atoi(portStr)
            if s.Port != port {
                continue
            }
        }
        if runningStr != "" {
            running := runningStr == "true"
            if s.IsRunning != running {
                continue
            }
        }
        result = append(result, s)
    }
    respond(w, http.StatusOK, result)
}

func respond(w http.ResponseWriter, code int, v any) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(code)
    json.NewEncoder(w).Encode(v)
}

// 使用例:
// GET /servers/1
// GET /servers?port=80&running=true
_ = strings.TrimPrefix
```

**ポイント：**
- Go 1.22+ で `r.PathValue("id")` が使えるようになった（以前は `strings.TrimPrefix` などで抽出）
- クエリパラメータは `r.URL.Query().Get("key")` で取得
- FastAPI は型アノテーションだけでクエリパラメータを自動パース・バリデーションしてくれる

</details>

---

### 問題 3-3: リクエストボディのバリデーション

**問題：** `POST /servers` でサーバーを登録するとき、以下のバリデーションを実装してください。
- `name` は必須、1〜50文字
- `ip_address` は必須、IPアドレス形式
- `port` は必須、1〜65535

<details>
<summary>解答</summary>

**Python（FastAPI + Pydantic）**
```python
import re
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field, field_validator

app = FastAPI()

class ServerCreate(BaseModel):
    name: str = Field(..., min_length=1, max_length=50)
    ip_address: str = Field(..., description="IPv4アドレス")
    port: int = Field(..., ge=1, le=65535)

    @field_validator("ip_address")
    @classmethod
    def validate_ip(cls, v: str) -> str:
        pattern = r"^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$"
        if not re.match(pattern, v):
            raise ValueError("有効なIPv4アドレスを入力してください")
        parts = v.split(".")
        if not all(0 <= int(p) <= 255 for p in parts):
            raise ValueError("各オクテットは0〜255である必要があります")
        return v

@app.post("/servers", status_code=201)
def create_server(payload: ServerCreate):
    return {"id": "new-id", **payload.model_dump()}

# バリデーションエラーは自動的に422 Unprocessable Entityを返す
```

**Go**
```go
package main

import (
    "encoding/json"
    "fmt"
    "net"
    "net/http"
    "strings"
)

type ServerCreate struct {
    Name      string `json:"name"`
    IPAddress string `json:"ip_address"`
    Port      int    `json:"port"`
}

type ValidationErrors struct {
    Errors []string `json:"errors"`
}

func (s ServerCreate) Validate() []string {
    var errs []string

    if len(s.Name) == 0 || len(s.Name) > 50 {
        errs = append(errs, "name は1〜50文字で入力してください")
    }
    if net.ParseIP(s.IPAddress) == nil {
        errs = append(errs, "ip_address は有効なIPアドレスを入力してください")
    }
    if s.Port < 1 || s.Port > 65535 {
        errs = append(errs, "port は1〜65535の範囲で入力してください")
    }
    return errs
}

func createServer(w http.ResponseWriter, r *http.Request) {
    var payload ServerCreate
    if err := json.NewDecoder(r.Body).Decode(&payload); err != nil {
        http.Error(w, `{"error":"invalid JSON"}`, http.StatusBadRequest)
        return
    }

    if errs := payload.Validate(); len(errs) > 0 {
        w.Header().Set("Content-Type", "application/json")
        w.WriteHeader(http.StatusUnprocessableEntity)
        json.NewEncoder(w).Encode(ValidationErrors{Errors: errs})
        return
    }

    respond(w, http.StatusCreated, map[string]any{
        "id":         "new-id",
        "name":       payload.Name,
        "ip_address": payload.IPAddress,
        "port":       payload.Port,
    })
}

func main() {
    http.HandleFunc("POST /servers", createServer)
    http.ListenAndServe(":8080", nil)
}

_ = fmt.Sprintf
_ = strings.TrimSpace
```

**ポイント：**
- FastAPI + Pydantic はバリデーションエラーを自動で422レスポンスにしてくれる
- Go はバリデーションロジックを手書きするか `go-playground/validator` などのライブラリを使う
- バリデーションは「信頼できない入力（ユーザー入力）」のみに適用する

</details>

---

### 問題 3-4: CRUDエンドポイントの実装

**問題：** インメモリのデータストアを使って以下の完全なCRUDを実装してください。
- `GET /servers` — 一覧取得
- `POST /servers` — 新規登録
- `GET /servers/{id}` — 個別取得
- `PUT /servers/{id}` — 更新
- `DELETE /servers/{id}` — 削除

<details>
<summary>解答</summary>

**Python（FastAPI）**
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import uuid

app = FastAPI()

class ServerCreate(BaseModel):
    name: str
    ip_address: str
    port: int = 80

class ServerUpdate(BaseModel):
    name: str | None = None
    port: int | None = None

class Server(ServerCreate):
    id: str

db: dict[str, Server] = {}

@app.get("/servers")
def list_servers() -> list[Server]:
    return list(db.values())

@app.post("/servers", status_code=201)
def create_server(payload: ServerCreate) -> Server:
    server = Server(id=str(uuid.uuid4()), **payload.model_dump())
    db[server.id] = server
    return server

@app.get("/servers/{server_id}")
def get_server(server_id: str) -> Server:
    if server_id not in db:
        raise HTTPException(status_code=404, detail="Server not found")
    return db[server_id]

@app.put("/servers/{server_id}")
def update_server(server_id: str, payload: ServerUpdate) -> Server:
    if server_id not in db:
        raise HTTPException(status_code=404, detail="Server not found")
    server = db[server_id]
    update_data = payload.model_dump(exclude_unset=True)
    updated = server.model_copy(update=update_data)
    db[server_id] = updated
    return updated

@app.delete("/servers/{server_id}", status_code=204)
def delete_server(server_id: str):
    if server_id not in db:
        raise HTTPException(status_code=404, detail="Server not found")
    del db[server_id]
```

**Go**
```go
package main

import (
    "encoding/json"
    "net/http"
    "sync"

    "github.com/google/uuid"
)

type Server struct {
    ID        string `json:"id"`
    Name      string `json:"name"`
    IPAddress string `json:"ip_address"`
    Port      int    `json:"port"`
}

var (
    mu sync.RWMutex
    db = map[string]Server{}
)

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("GET /servers",          listServers)
    mux.HandleFunc("POST /servers",         createServer)
    mux.HandleFunc("GET /servers/{id}",     getServer)
    mux.HandleFunc("PUT /servers/{id}",     updateServer)
    mux.HandleFunc("DELETE /servers/{id}",  deleteServer)
    http.ListenAndServe(":8080", mux)
}

func listServers(w http.ResponseWriter, r *http.Request) {
    mu.RLock()
    defer mu.RUnlock()
    servers := make([]Server, 0, len(db))
    for _, s := range db {
        servers = append(servers, s)
    }
    respond(w, http.StatusOK, servers)
}

func createServer(w http.ResponseWriter, r *http.Request) {
    var s Server
    if err := json.NewDecoder(r.Body).Decode(&s); err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }
    s.ID = uuid.NewString()
    mu.Lock()
    db[s.ID] = s
    mu.Unlock()
    respond(w, http.StatusCreated, s)
}

func getServer(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    mu.RLock()
    s, ok := db[id]
    mu.RUnlock()
    if !ok {
        http.Error(w, `{"error":"not found"}`, http.StatusNotFound)
        return
    }
    respond(w, http.StatusOK, s)
}

func updateServer(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    mu.Lock()
    defer mu.Unlock()
    s, ok := db[id]
    if !ok {
        http.Error(w, `{"error":"not found"}`, http.StatusNotFound)
        return
    }
    if err := json.NewDecoder(r.Body).Decode(&s); err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }
    s.ID = id // IDが上書きされないように
    db[id] = s
    respond(w, http.StatusOK, s)
}

func deleteServer(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    mu.Lock()
    defer mu.Unlock()
    if _, ok := db[id]; !ok {
        http.Error(w, `{"error":"not found"}`, http.StatusNotFound)
        return
    }
    delete(db, id)
    w.WriteHeader(http.StatusNoContent)
}

func respond(w http.ResponseWriter, code int, v any) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(code)
    json.NewEncoder(w).Encode(v)
}
```

**ポイント：**
- `PUT` は全フィールドの更新、`PATCH` は部分更新 — RESTの慣習に従う
- Go は並行アクセス対策に `sync.RWMutex` が必要（読み取りは複数同時OK、書き込みは排他）
- FastAPI の `exclude_unset=True` は送信されたフィールドだけを更新する（PATCH的な部分更新）

</details>

---

### 問題 3-5: ページネーション

**問題：** `GET /servers?page=1&per_page=10` のようなページネーションを実装してください。レスポンスには総件数・現在ページ・総ページ数も含めてください。

<details>
<summary>解答</summary>

**Python（FastAPI）**
```python
import math
from fastapi import FastAPI, Query
from pydantic import BaseModel

app = FastAPI()

class Server(BaseModel):
    id: str
    name: str

class PaginatedResponse(BaseModel):
    data: list[Server]
    total: int
    page: int
    per_page: int
    total_pages: int

# ダミーデータ
servers = [Server(id=str(i), name=f"server-{i:02d}") for i in range(1, 51)]

@app.get("/servers")
def list_servers(
    page: int = Query(1, ge=1),
    per_page: int = Query(10, ge=1, le=100),
) -> PaginatedResponse:
    total = len(servers)
    total_pages = math.ceil(total / per_page)
    start = (page - 1) * per_page
    end = start + per_page
    return PaginatedResponse(
        data=servers[start:end],
        total=total,
        page=page,
        per_page=per_page,
        total_pages=total_pages,
    )
```

**Go**
```go
package main

import (
    "encoding/json"
    "math"
    "net/http"
    "strconv"
)

type Server struct {
    ID   string `json:"id"`
    Name string `json:"name"`
}

type PaginatedResponse struct {
    Data       []Server `json:"data"`
    Total      int      `json:"total"`
    Page       int      `json:"page"`
    PerPage    int      `json:"per_page"`
    TotalPages int      `json:"total_pages"`
}

var servers []Server

func init() {
    for i := 1; i <= 50; i++ {
        servers = append(servers, Server{
            ID:   strconv.Itoa(i),
            Name: "server-" + strconv.Itoa(i),
        })
    }
}

func listServers(w http.ResponseWriter, r *http.Request) {
    q := r.URL.Query()
    page, _ := strconv.Atoi(q.Get("page"))
    perPage, _ := strconv.Atoi(q.Get("per_page"))
    if page < 1 {
        page = 1
    }
    if perPage < 1 || perPage > 100 {
        perPage = 10
    }

    total := len(servers)
    totalPages := int(math.Ceil(float64(total) / float64(perPage)))
    start := (page - 1) * perPage
    end := start + perPage
    if end > total {
        end = total
    }

    resp := PaginatedResponse{
        Data:       servers[start:end],
        Total:      total,
        Page:       page,
        PerPage:    perPage,
        TotalPages: totalPages,
    }
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(resp)
}
```

**ポイント：**
- ページネーションは大量データを扱うAPIの必須実装
- `total_pages` をレスポンスに含めるとクライアント側で「次ページがあるか」判断できる
- DBを使う場合は `LIMIT` + `OFFSET` でSQLレベルでページネーションする（全件取得してからスライスは非効率）

</details>

---

### 問題 3-6: ミドルウェア（ロギング・リクエストID）

**問題：** 全エンドポイントに `X-Request-ID` ヘッダーを付与し、アクセスログを出力するミドルウェアを実装してください。

<details>
<summary>解答</summary>

**Python（FastAPI）**
```python
import uuid
import time
import logging
from fastapi import FastAPI, Request, Response

app = FastAPI()
logger = logging.getLogger(__name__)

@app.middleware("http")
async def request_id_middleware(request: Request, call_next):
    request_id = str(uuid.uuid4())
    start = time.time()

    response: Response = await call_next(request)

    elapsed = time.time() - start
    response.headers["X-Request-ID"] = request_id
    logger.info(
        "%s %s status=%d duration=%.3fs request_id=%s",
        request.method, request.url.path,
        response.status_code, elapsed, request_id,
    )
    return response
```

**Go**
```go
package main

import (
    "log/slog"
    "net/http"
    "time"

    "github.com/google/uuid"
)

type wrappedWriter struct {
    http.ResponseWriter
    statusCode int
}

func (w *wrappedWriter) WriteHeader(code int) {
    w.statusCode = code
    w.ResponseWriter.WriteHeader(code)
}

func requestIDMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        requestID := uuid.NewString()
        start := time.Now()

        ww := &wrappedWriter{ResponseWriter: w, statusCode: http.StatusOK}
        next.ServeHTTP(ww, r)

        w.Header().Set("X-Request-ID", requestID)
        slog.Info("request",
            "method", r.Method,
            "path", r.URL.Path,
            "status", ww.statusCode,
            "duration", time.Since(start),
            "request_id", requestID,
        )
    })
}
```

**ポイント：**
- `X-Request-ID` は分散トレーシングの基本 — ログとリクエストを紐づけるキー
- Go では `ResponseWriter` をラップしてステータスコードを取得する必要がある
- **インフラ比喩：** Nginx の `$request_id` 変数やアクセスログの仕組みをアプリ内で実装するイメージ

</details>

---

### 問題 3-7: レート制限

**問題：** 同一IPアドレスから1分間に60回以上リクエストが来た場合に429 Too Many Requestsを返すミドルウェアを実装してください。

<details>
<summary>解答</summary>

**Python**
```python
import time
from collections import defaultdict
from threading import Lock
from fastapi import FastAPI, Request, HTTPException

app = FastAPI()

# {ip: [timestamp, ...]} のシンプルなスライディングウィンドウ
request_counts: dict[str, list[float]] = defaultdict(list)
lock = Lock()
LIMIT = 60
WINDOW = 60.0  # 秒

@app.middleware("http")
async def rate_limit_middleware(request: Request, call_next):
    ip = request.client.host
    now = time.time()

    with lock:
        # ウィンドウ外のタイムスタンプを削除
        request_counts[ip] = [t for t in request_counts[ip] if now - t < WINDOW]

        if len(request_counts[ip]) >= LIMIT:
            raise HTTPException(
                status_code=429,
                detail="Too Many Requests",
                headers={"Retry-After": "60"},
            )
        request_counts[ip].append(now)

    return await call_next(request)
```

**Go**
```go
package main

import (
    "net/http"
    "sync"
    "time"
)

type rateLimiter struct {
    mu       sync.Mutex
    requests map[string][]time.Time
    limit    int
    window   time.Duration
}

func newRateLimiter(limit int, window time.Duration) *rateLimiter {
    return &rateLimiter{
        requests: make(map[string][]time.Time),
        limit:    limit,
        window:   window,
    }
}

func (rl *rateLimiter) allow(ip string) bool {
    rl.mu.Lock()
    defer rl.mu.Unlock()

    now := time.Now()
    cutoff := now.Add(-rl.window)

    // ウィンドウ外のリクエストを削除
    var valid []time.Time
    for _, t := range rl.requests[ip] {
        if t.After(cutoff) {
            valid = append(valid, t)
        }
    }

    if len(valid) >= rl.limit {
        rl.requests[ip] = valid
        return false
    }

    rl.requests[ip] = append(valid, now)
    return true
}

func rateLimitMiddleware(rl *rateLimiter, next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ip := r.RemoteAddr
        if !rl.allow(ip) {
            w.Header().Set("Retry-After", "60")
            http.Error(w, "Too Many Requests", http.StatusTooManyRequests)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```

**ポイント：**
- これはスライディングウィンドウアルゴリズム — 直近の `window` 秒以内のリクエスト数を数える
- 本番では Redis を使い、複数インスタンス間でカウンターを共有する
- **インフラ比喩：** Nginx の `limit_req_zone` / `limit_req` ディレクティブと同じ概念

</details>

---

### 問題 3-8: エラーレスポンスの統一

**問題：** すべてのエラーレスポンスを統一したJSON形式 `{"error": {"code": "NOT_FOUND", "message": "..."}}` で返す仕組みを実装してください。

<details>
<summary>解答</summary>

**Python（FastAPI）**
```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError

app = FastAPI()

class AppError(Exception):
    def __init__(self, code: str, message: str, status: int = 400):
        self.code = code
        self.message = message
        self.status = status

def error_response(code: str, message: str) -> dict:
    return {"error": {"code": code, "message": message}}

@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    return JSONResponse(
        status_code=exc.status,
        content=error_response(exc.code, exc.message),
    )

@app.exception_handler(RequestValidationError)
async def validation_error_handler(request: Request, exc: RequestValidationError):
    return JSONResponse(
        status_code=422,
        content=error_response("VALIDATION_ERROR", str(exc.errors())),
    )

@app.get("/servers/{server_id}")
def get_server(server_id: str):
    raise AppError("NOT_FOUND", f"Server {server_id} not found", status=404)
```

**Go**
```go
package main

import (
    "encoding/json"
    "net/http"
)

type ErrorDetail struct {
    Code    string `json:"code"`
    Message string `json:"message"`
}

type ErrorResponse struct {
    Error ErrorDetail `json:"error"`
}

func respondError(w http.ResponseWriter, code int, errCode, message string) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(code)
    json.NewEncoder(w).Encode(ErrorResponse{
        Error: ErrorDetail{Code: errCode, Message: message},
    })
}

func getServer(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")
    if _, ok := db[id]; !ok {
        respondError(w, http.StatusNotFound, "NOT_FOUND",
            "Server "+id+" not found")
        return
    }
    // ...
}
```

**ポイント：**
- エラーレスポンスの形式を統一するとクライアント側の実装が楽になる
- `code` フィールド（機械可読）と `message` フィールド（人間可読）を分けるのがベストプラクティス
- FastAPI は `exception_handler` でアプリ全体のエラーハンドリングを一元管理できる

</details>

---

### 問題 3-9: CORS設定

**問題：** フロントエンド（`http://localhost:3000`）からのリクエストを許可するCORS設定を実装してください。プリフライトリクエスト（OPTIONS）も適切に処理してください。

<details>
<summary>解答</summary>

**Python（FastAPI）**
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # 本番では具体的なドメインを指定
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)

@app.get("/servers")
def list_servers():
    return []
```

**Go**
```go
package main

import (
    "net/http"
)

func corsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        origin := r.Header.Get("Origin")
        if origin == "http://localhost:3000" {
            w.Header().Set("Access-Control-Allow-Origin", origin)
            w.Header().Set("Access-Control-Allow-Credentials", "true")
            w.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
            w.Header().Set("Access-Control-Allow-Headers", "Authorization, Content-Type")
        }

        // プリフライトリクエスト（OPTIONS）への応答
        if r.Method == http.MethodOptions {
            w.WriteHeader(http.StatusNoContent)
            return
        }

        next.ServeHTTP(w, r)
    })
}

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("GET /servers", func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte("[]"))
    })
    http.ListenAndServe(":8080", corsMiddleware(mux))
}
```

**ポイント：**
- CORS はブラウザのセキュリティ機構 — サーバー側がどのオリジンを許可するかをヘッダーで伝える
- `Access-Control-Allow-Origin: *` はワイルドカード許可 — 開発環境以外では使わない
- プリフライトリクエスト（OPTIONS）は実際のリクエスト前にブラウザが自動で送る「許可確認」
- **インフラ比喩：** Nginx の `add_header Access-Control-Allow-Origin` に相当

</details>
