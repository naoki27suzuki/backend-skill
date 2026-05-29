# 7. Docker

> **インフラ視点の補足**  
> コンテナ運用は得意分野のはずです。ここでは「アプリ開発者として書く Dockerfile と docker-compose」に焦点を当てます。インフラ視点でのセキュリティ・最適化のコツも含めます。

---

### 問題 7-1: 基本的なDockerfile

**問題：** Python/Go アプリのための最もシンプルなDockerfileを書いてください。まずは動くことを優先し、次の問題でセキュリティ・サイズを改善します。

<details>
<summary>解答</summary>

**Python（FastAPI）**
```dockerfile
FROM python:3.12

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .

EXPOSE 8080
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
```

**Go**
```dockerfile
FROM golang:1.23

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -o server ./cmd/server

EXPOSE 8080
CMD ["/app/server"]
```

**問題点（次の問題で解消する）：**
- イメージサイズが大きい（Python: ~1GB、Go: ~800MB）
- root ユーザーで動作している → セキュリティリスク
- ビルドツールが実行イメージに含まれている

</details>

---

### 問題 7-2: マルチステージビルド Dockerfile

**問題：** マルチステージビルドを使って、イメージサイズとセキュリティを改善してください。

<details>
<summary>解答</summary>

**Python（FastAPI）**
```dockerfile
# --- ビルドステージ ---
FROM python:3.12-slim AS builder

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --target=/app/deps -r requirements.txt

# --- 実行ステージ ---
FROM python:3.12-slim AS runtime

RUN useradd -r -u 1001 appuser

WORKDIR /app
COPY --from=builder /app/deps /app/deps
COPY src/ ./src/

ENV PYTHONPATH=/app/deps
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

USER appuser
EXPOSE 8080
CMD ["python", "-m", "uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

**Go**
```dockerfile
# --- ビルドステージ ---
FROM golang:1.23-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o server ./cmd/server

# --- 実行ステージ（最小イメージ）---
FROM gcr.io/distroless/static-debian12

COPY --from=builder /app/server /server

USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/server"]
```

**イメージサイズ比較：**
```
python:3.12           1.02GB
python:3.12-slim       131MB  ← -slim で大幅削減
マルチステージ           ~80MB

golang:1.23           ~800MB
distroless/static      ~5MB   ← Goは静的バイナリなのでここまで小さくできる
```

**ポイント：**
- `-ldflags="-w -s"` でデバッグ情報を削除 → バイナリサイズ削減
- `distroless` はシェルもパッケージマネージャもない — `docker exec` で入れない

</details>

---

### 問題 7-3: .dockerignore の設定

**問題：** 不要なファイルをビルドコンテキストから除外する `.dockerignore` を作成してください。

<details>
<summary>解答</summary>

**Python プロジェクト用 .dockerignore**
```dockerignore
# Gitファイル
.git
.gitignore

# Python キャッシュ
__pycache__
*.py[cod]
*.pyo
.pytest_cache
.mypy_cache
.ruff_cache

# 仮想環境
.venv
venv
env

# テスト・ドキュメント
tests/
docs/
*.md
*.rst

# 環境設定（秘密情報を含む可能性）
.env
.env.*
!.env.example

# IDE
.vscode
.idea
```

**Go プロジェクト用 .dockerignore**
```dockerignore
.git
.gitignore
*.md
tests/
docs/
.env
.env.*
!.env.example
.vscode
.idea
# テストファイル
**/*_test.go
```

**ポイント：**
- `.dockerignore` がないと `COPY . .` でプロジェクト全体がDocker デーモンに送られる
- `.env` ファイルをビルドコンテキストから除外することはセキュリティ上重要
- ビルドコンテキストが小さいほど `docker build` が速い

</details>

---

### 問題 7-4: docker-compose による開発環境

**問題：** アプリ + PostgreSQL + Redis の開発環境 `docker-compose.yml` を作成してください。ホットリロードにも対応すること。

<details>
<summary>解答</summary>

```yaml
# docker-compose.yml
services:
  app:
    build:
      context: .
      target: builder
    ports:
      - "8080:8080"
    env_file:
      - .env.local  # 秘密情報は env_file で管理
    environment:
      - APP_ENV=development
    volumes:
      - .:/app
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    command: uvicorn src.main:app --host 0.0.0.0 --port 8080 --reload

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: devpass
      POSTGRES_DB: devdb
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./migrations/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U dev -d devdb"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes  # 永続化

volumes:
  postgres_data:
```

```bash
# .env.local（.gitignore に追加）
DATABASE_URL=postgresql://dev:devpass@db:5432/devdb
REDIS_URL=redis://redis:6379
SECRET_KEY=local-dev-secret-key-not-for-production
```

**ポイント：**
- `condition: service_healthy` は実際にDBが受け付け可能になるまで待つ
- `volumes: - .:/app` でローカルの変更がコンテナ内に即時反映
- `env_file` で秘密情報を管理 → `environment:` に直接書かない

</details>

---

### 問題 7-5: ヘルスチェックと graceful shutdown

**問題：** Dockerが使う `HEALTHCHECK` 用エンドポイントと、`SIGTERM` を受けたときに graceful shutdown するアプリを実装してください。

<details>
<summary>解答</summary>

**Python（FastAPI）**
```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    print("Starting up...")
    # DB接続、キャッシュウォームアップなど
    yield
    # シャットダウン時のクリーンアップ
    print("Shutting down...")
    # DB接続プールのクローズなど

app = FastAPI(lifespan=lifespan)

@app.get("/health")
def health():
    return {"status": "ok"}
```

**Go**
```go
package main

import (
    "context"
    "log/slog"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
    })

    srv := &http.Server{Addr: ":8080", Handler: mux}

    go func() {
        if err := srv.ListenAndServe(); err != http.ErrServerClosed {
            slog.Error("server error", "err", err)
            os.Exit(1)
        }
    }()
    slog.Info("server started")

    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)
    <-quit

    slog.Info("shutting down...")
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    if err := srv.Shutdown(ctx); err != nil {
        slog.Error("shutdown error", "err", err)
    }
}
```

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
    CMD wget -qO- http://localhost:8080/health || exit 1
```

**ポイント：**
- `SIGTERM` はコンテナ停止（`docker stop`）やK8s Pod削除で送られる
- graceful shutdown がないと処理中のリクエストが強制切断される（502）
- K8sでは `terminationGracePeriodSeconds` と合わせて設定する

</details>

---

### 問題 7-6: 環境ごとのDockerfile分岐

**問題：** 開発環境（ホットリロード付き）と本番環境（最小イメージ）を同一Dockerfileで切り替えられるようにしてください。

<details>
<summary>解答</summary>

**Python（マルチターゲット）**
```dockerfile
# --- 共通ベース ---
FROM python:3.12-slim AS base
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# --- 開発用ステージ ---
FROM base AS development
RUN pip install --no-cache-dir watchfiles  # ホットリロード
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080", "--reload"]

# --- 本番用ステージ ---
FROM base AS production
RUN useradd -r -u 1001 appuser
COPY src/ ./src/
USER appuser
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "4"]
```

```bash
# ターゲットを指定してビルド
docker build --target development -t myapp:dev .
docker build --target production  -t myapp:prod .
```

```yaml
# docker-compose.yml（開発用）
services:
  app:
    build:
      context: .
      target: development  # ここで切り替え
```

**Go**
```dockerfile
FROM golang:1.23-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o server ./cmd/server

# 開発用（デバッグツール付き）
FROM golang:1.23-alpine AS development
WORKDIR /app
RUN go install github.com/air-verse/air@latest
COPY . .
CMD ["air"]  # ホットリロード

# 本番用（最小）
FROM gcr.io/distroless/static-debian12 AS production
COPY --from=builder /app/server /server
USER nonroot:nonroot
ENTRYPOINT ["/server"]
```

**ポイント：**
- `--target` で同一Dockerfileからビルドターゲットを切り替える
- 本番用は `--workers 4` でマルチプロセス起動（CPUコア数に合わせる）
- Go の `air` はホットリロードツール — ファイル変更を検知して自動再ビルド

</details>

---

### 問題 7-7: セキュリティスキャン

**問題：** Dockerイメージの脆弱性スキャンを行い、結果を解釈してください。

<details>
<summary>解答</summary>

```bash
# Trivy（最もよく使われるコンテナスキャナ）
brew install trivy  # macOS
docker run aquasec/trivy image myapp:latest

# 出力例
# myapp:latest (debian 12.4)
# ==============================================
# Total: 5 (CRITICAL: 1, HIGH: 2, MEDIUM: 2)
#
# ┌─────────────┬─────────────────┬──────────┬──────────────────┐
# │   Library   │  Vulnerability  │ Severity │    Fixed Version │
# ├─────────────┼─────────────────┼──────────┼──────────────────┤
# │ libssl3     │ CVE-2024-XXXXX  │ CRITICAL │ 3.0.12-1         │
# └─────────────┴─────────────────┴──────────┴──────────────────┘

# CIで特定severity以上があればfail
trivy image --exit-code 1 --severity CRITICAL myapp:latest
```

```yaml
# GitHub Actions での自動スキャン
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          severity: CRITICAL,HIGH
          exit-code: 1
```

**対策：**
1. ベースイメージを定期的に更新する（`FROM python:3.12-slim@sha256:...` でダイジェスト固定）
2. 不要なパッケージをインストールしない
3. `distroless` や `scratch` で攻撃面を最小化

**ポイント：**
- **インフラ比喩：** `yum update` や `apt upgrade` でOSパッチを当てるのと同じ感覚
- CRITICAL/HIGH の脆弱性はデプロイ前に対処する
- ゼロ脆弱性は現実的には難しい — 対応方針（受け入れ/修正/緩和）を決めておく

</details>

---

### 問題 7-8: docker-compose でのサービス依存関係とネットワーク

**問題：** アプリが起動する前にDBのマイグレーションが完了するよう、マイグレーション専用コンテナを作成してください。また、コンテナ間のネットワーク分離も設定してください。

<details>
<summary>解答</summary>

```yaml
services:
  migrate:
    build: .
    command: alembic upgrade head
    environment:
      DATABASE_URL: postgresql://dev:devpass@db:5432/devdb
    depends_on:
      db:
        condition: service_healthy
    networks:
      - backend

  app:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      migrate:
        condition: service_completed_successfully  # マイグレーション完了後に起動
      db:
        condition: service_healthy
      redis:
        condition: service_started
    networks:
      - backend
      - frontend  # Nginxからのみアクセス可能

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    depends_on:
      - app
    networks:
      - frontend  # app への通信のみ

  db:
    image: postgres:16-alpine
    networks:
      - backend  # app と migrate からのみアクセス可能（外部公開しない）
    # ports: を書かない = ホストからアクセス不可

  redis:
    image: redis:7-alpine
    networks:
      - backend

networks:
  frontend:  # nginx ↔ app
  backend:   # app ↔ db ↔ redis
```

**ポイント：**
- `service_completed_successfully` でマイグレーション完了を待てる（Docker Compose v2.20+）
- ネットワーク分離でDBをフロントエンドネットワークから隔離する
- DBの `ports:` を書かないと外部（ホスト）からアクセスできなくなる → セキュリティ向上

</details>
