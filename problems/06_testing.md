# 6. テスト

> **インフラ視点の補足**  
> インフラでは `nagios check` や `curl` でヘルスチェックをしますが、コードのテストは「本番で壊れる前に自動で検証する仕組み」です。特にユニットテストとインテグレーションテストの区別を意識することが重要です。

---

### 問題 6-1: ユニットテスト（基本）

**問題：** `classify_status` 関数のユニットテストを書いてください。境界値テストを含めること。

<details>
<summary>解答</summary>

**Python（pytest）**
```python
# test_status.py
import pytest
from main import classify_status

@pytest.mark.parametrize("code,expected", [
    (200, "success"),
    (201, "success"),
    (299, "success"),
    (300, "unknown"),   # 境界値
    (400, "client error"),
    (404, "client error"),
    (499, "client error"),
    (500, "server error"),
    (503, "server error"),
    (599, "server error"),
    (100, "unknown"),
])
def test_classify_status(code: int, expected: str):
    assert classify_status(code) == expected

# 実行: pytest -v
```

**Go**
```go
// status_test.go
package main

import (
    "fmt"
    "testing"
)

func TestClassifyStatus(t *testing.T) {
    tests := []struct {
        code     int
        expected string
    }{
        {200, "success"},
        {201, "success"},
        {299, "success"},
        {300, "unknown"},
        {400, "client error"},
        {404, "client error"},
        {500, "server error"},
        {503, "server error"},
        {100, "unknown"},
    }
    for _, tt := range tests {
        t.Run(fmt.Sprintf("status_%d", tt.code), func(t *testing.T) {
            got := classifyStatus(tt.code)
            if got != tt.expected {
                t.Errorf("classifyStatus(%d) = %q, want %q", tt.code, got, tt.expected)
            }
        })
    }
}

// 実行: go test ./...
```

**ポイント：**
- テーブルドリブンテスト（テストケースを配列で定義）は Go の典型的スタイル
- 境界値（199, 200, 299, 300など）のテストは特に重要
- **テスト名を意味のある名前に** — `t.Run("status_200", ...)` で失敗時に一目でわかる

</details>

---

### 問題 6-2: エラーケースのテスト

**問題：** `divide(a, b)` 関数（ゼロ除算時はエラー返却）について、正常ケースと異常ケース両方のテストを書いてください。

<details>
<summary>解答</summary>

**Python**
```python
import pytest
from main import divide

def test_divide_normal():
    q, r = divide(17, 5)
    assert q == 3
    assert r == 2

def test_divide_even():
    q, r = divide(10, 2)
    assert q == 5
    assert r == 0

def test_divide_by_zero():
    with pytest.raises(ValueError, match="ゼロ除算"):
        divide(10, 0)

@pytest.mark.parametrize("a,b,expected_q,expected_r", [
    (10, 3, 3, 1),
    (100, 7, 14, 2),
    (0, 5, 0, 0),
    (-7, 3, -3, 2),  # Pythonの負数除算
])
def test_divide_parametrized(a, b, expected_q, expected_r):
    q, r = divide(a, b)
    assert q == expected_q
    assert r == expected_r
```

**Go**
```go
package main

import (
    "testing"
)

func TestDivide(t *testing.T) {
    q, r, err := divide(17, 5)
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if q != 3 || r != 2 {
        t.Errorf("divide(17,5) = (%d,%d), want (3,2)", q, r)
    }
}

func TestDivideByZero(t *testing.T) {
    _, _, err := divide(10, 0)
    if err == nil {
        t.Error("expected error for divide by zero, got nil")
    }
}

func TestDivideTable(t *testing.T) {
    tests := []struct{ a, b, wantQ, wantR int }{
        {10, 3, 3, 1},
        {100, 7, 14, 2},
        {0, 5, 0, 0},
    }
    for _, tt := range tests {
        q, r, err := divide(tt.a, tt.b)
        if err != nil {
            t.Errorf("divide(%d,%d): unexpected error: %v", tt.a, tt.b, err)
            continue
        }
        if q != tt.wantQ || r != tt.wantR {
            t.Errorf("divide(%d,%d) = (%d,%d), want (%d,%d)",
                tt.a, tt.b, q, r, tt.wantQ, tt.wantR)
        }
    }
}
```

**ポイント：**
- 正常ケース・エラーケース・境界値ケースを必ずセットで書く
- `t.Fatal` はテストを即停止、`t.Error` は続行する — 前者は前提条件の失敗に使う

</details>

---

### 問題 6-3: HTTPエンドポイントのテスト

**問題：** `GET /health` と `POST /servers` エンドポイントのテストを書いてください。実際にサーバーを起動せずにテストすること。

<details>
<summary>解答</summary>

**Python（FastAPI + TestClient）**
```python
# test_api.py
import pytest
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_health_check():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok", "version": "1.0.0"}

def test_health_check_method_not_allowed():
    response = client.post("/health")
    assert response.status_code == 405

def test_create_server():
    response = client.post("/servers", json={
        "name": "web-01",
        "ip_address": "10.0.0.1",
        "port": 80,
    })
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == "web-01"
    assert "id" in data

def test_create_server_validation_error():
    response = client.post("/servers", json={
        "name": "",  # 空文字はNG
        "ip_address": "not-an-ip",
        "port": 99999,  # 範囲外
    })
    assert response.status_code == 422
```

**Go**
```go
// api_test.go
package main

import (
    "bytes"
    "encoding/json"
    "net/http"
    "net/http/httptest"
    "testing"
)

func TestHealthHandler(t *testing.T) {
    req := httptest.NewRequest(http.MethodGet, "/health", nil)
    w := httptest.NewRecorder()
    healthHandler(w, req)

    res := w.Result()
    if res.StatusCode != http.StatusOK {
        t.Errorf("got %d, want %d", res.StatusCode, http.StatusOK)
    }
    var body map[string]string
    json.NewDecoder(res.Body).Decode(&body)
    if body["status"] != "ok" {
        t.Errorf("body.status = %q, want \"ok\"", body["status"])
    }
}

func TestCreateServer(t *testing.T) {
    payload := map[string]any{
        "name": "web-01", "ip_address": "10.0.0.1", "port": 80,
    }
    body, _ := json.Marshal(payload)
    req := httptest.NewRequest(http.MethodPost, "/servers", bytes.NewReader(body))
    req.Header.Set("Content-Type", "application/json")
    w := httptest.NewRecorder()

    createServer(w, req)

    if w.Code != http.StatusCreated {
        t.Errorf("got %d, want %d", w.Code, http.StatusCreated)
    }
    var server Server
    json.NewDecoder(w.Body).Decode(&server)
    if server.Name != "web-01" {
        t.Errorf("server.Name = %q, want \"web-01\"", server.Name)
    }
    if server.ID == "" {
        t.Error("server.ID should not be empty")
    }
}
```

**ポイント：**
- `httptest.NewRecorder()` はHTTPレスポンスをメモリ上でキャプチャ — ポートを使わない
- FastAPI の `TestClient` も同様にASGIアプリをインメモリで動かす
- **インフラ比喩：** `curl` でヘルスチェックするのと同じことをコード上で自動化している

</details>

---

### 問題 6-4: モック・スタブを使ったテスト

**問題：** DBに依存する `get_server_by_id` 関数をモックを使ってテストしてください。「見つかった場合」と「見つからなかった場合」の両方をテストすること。

<details>
<summary>解答</summary>

**Python（pytest + MagicMock）**
```python
# test_service.py
from unittest.mock import MagicMock
import pytest
from service import get_server_by_id
from models import Server
from errors import NotFoundError

def test_get_server_found():
    mock_session = MagicMock()
    mock_session.get.return_value = Server(
        id="srv-1", name="web-01", ip_address="10.0.0.1", port=80
    )
    result = get_server_by_id(mock_session, "srv-1")
    assert result.name == "web-01"
    mock_session.get.assert_called_once_with(Server, "srv-1")

def test_get_server_not_found():
    mock_session = MagicMock()
    mock_session.get.return_value = None
    with pytest.raises(NotFoundError) as exc_info:
        get_server_by_id(mock_session, "unknown")
    assert "unknown" in str(exc_info.value)
```

**Go（インターフェースでモック）**
```go
// repository.go
type ServerRepository interface {
    GetByID(id string) (*Server, error)
    List() ([]Server, error)
    Create(s Server) error
    Delete(id string) error
}

// db_repository.go（本番用）
type DBRepository struct{ db *sql.DB }
func (r *DBRepository) GetByID(id string) (*Server, error) { /* DBから取得 */ return nil, nil }
func (r *DBRepository) List() ([]Server, error)            { return nil, nil }
func (r *DBRepository) Create(s Server) error              { return nil }
func (r *DBRepository) Delete(id string) error             { return nil }

// mock_repository.go（テスト用）
type MockRepository struct {
    servers map[string]Server
}
func (m *MockRepository) GetByID(id string) (*Server, error) {
    s, ok := m.servers[id]
    if !ok {
        return nil, &NotFoundError{Resource: "Server", ID: id}
    }
    return &s, nil
}
func (m *MockRepository) List() ([]Server, error) {
    ss := make([]Server, 0, len(m.servers))
    for _, s := range m.servers { ss = append(ss, s) }
    return ss, nil
}
func (m *MockRepository) Create(s Server) error { m.servers[s.ID] = s; return nil }
func (m *MockRepository) Delete(id string) error {
    if _, ok := m.servers[id]; !ok {
        return &NotFoundError{Resource: "Server", ID: id}
    }
    delete(m.servers, id)
    return nil
}

// service_test.go
func TestGetServerByID(t *testing.T) {
    repo := &MockRepository{servers: map[string]Server{
        "srv-1": {ID: "srv-1", Name: "web-01"},
    }}

    s, err := getServerByID(repo, "srv-1")
    if err != nil || s.Name != "web-01" {
        t.Errorf("expected web-01, got %+v, err: %v", s, err)
    }

    _, err = getServerByID(repo, "unknown")
    if err == nil {
        t.Error("expected error for unknown ID")
    }
}
```

**ポイント：**
- Go はインターフェースでモックを定義するのが標準パターン（外部ライブラリ不要）
- `MagicMock` は柔軟だが呼び出し確認（`assert_called_once_with`）もできる
- DBをモックすると高速・安定したテストが書けるが、本番のSQLとズレる可能性もある

</details>

---

### 問題 6-5: テストフィクスチャとセットアップ

**問題：** テスト用のDBセットアップ（テーブル作成・初期データ投入）と後片付け（テーブル削除）を行うフィクスチャを実装してください。

<details>
<summary>解答</summary>

**Python（pytest fixture）**
```python
# conftest.py
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import Session
from models import Base, Server

TEST_DB_URL = "postgresql://test:test@localhost:5432/testdb"

@pytest.fixture(scope="session")
def engine():
    """テストセッション全体で一度だけ作成"""
    engine = create_engine(TEST_DB_URL)
    Base.metadata.create_all(engine)
    yield engine
    Base.metadata.drop_all(engine)  # 後片付け

@pytest.fixture(scope="function")
def session(engine):
    """各テスト関数ごとにロールバック"""
    connection = engine.connect()
    transaction = connection.begin()
    session = Session(bind=connection)
    yield session
    session.close()
    transaction.rollback()  # テスト後にデータをリセット
    connection.close()

@pytest.fixture
def sample_servers(session):
    """テスト用初期データ"""
    servers = [
        Server(id="1", name="web-01", ip_address="10.0.0.1", port=80),
        Server(id="2", name="db-01",  ip_address="10.0.0.2", port=5432),
    ]
    for s in servers:
        session.add(s)
    session.flush()
    return servers

def test_list_servers(session, sample_servers):
    result = list_servers(session)
    assert len(result) == 2
```

**Go（TestMain + サブテスト）**
```go
// main_test.go
package main

import (
    "database/sql"
    "os"
    "testing"
)

var testDB *sql.DB

func TestMain(m *testing.M) {
    // テスト全体のセットアップ
    db, err := sql.Open("postgres", os.Getenv("TEST_DATABASE_URL"))
    if err != nil {
        panic(err)
    }
    testDB = db
    setupSchema(testDB)

    code := m.Run() // テスト実行

    // 後片付け
    testDB.Exec("DROP TABLE IF EXISTS servers")
    db.Close()

    os.Exit(code)
}

func setupSchema(db *sql.DB) {
    db.Exec(`CREATE TABLE IF NOT EXISTS servers (
        id TEXT PRIMARY KEY, name TEXT, ip_address TEXT, port INTEGER
    )`)
}

func cleanupDB(t *testing.T) {
    t.Helper()
    testDB.Exec("DELETE FROM servers")
}

func TestListServers(t *testing.T) {
    cleanupDB(t)
    defer cleanupDB(t) // テスト後もクリア

    // 初期データ投入
    testDB.Exec(`INSERT INTO servers VALUES ('1', 'web-01', '10.0.0.1', 80)`)
    testDB.Exec(`INSERT INTO servers VALUES ('2', 'db-01',  '10.0.0.2', 5432)`)

    servers, err := listServers(testDB)
    if err != nil {
        t.Fatal(err)
    }
    if len(servers) != 2 {
        t.Errorf("got %d servers, want 2", len(servers))
    }
}
```

**ポイント：**
- pytest の `scope="function"` フィクスチャはテストごとにロールバック → データ汚染なし
- Go の `TestMain` でグローバルなセットアップ/後片付けを行う
- テストDBは本番と別のDBを使う — 環境変数で切り替える

</details>

---

### 問題 6-6: テストカバレッジ

**問題：** テストカバレッジを計測し、カバレッジが低い箇所を特定して追加テストを書いてください。

<details>
<summary>解答</summary>

**Python（pytest-cov）**
```bash
# インストール
pip install pytest-cov

# カバレッジ計測
pytest --cov=src --cov-report=term-missing --cov-report=html

# 出力例
# Name              Stmts   Miss  Cover   Missing
# src/service.py       50     10    80%   45-50, 78-82
```

```python
# .coveragerc
[run]
source = src
omit =
    src/migrations/*
    src/tests/*

[report]
fail_under = 80  # 80%未満でCIを落とす
```

**Go**
```bash
# カバレッジ計測
go test ./... -cover

# 詳細レポート生成
go test ./... -coverprofile=coverage.out
go tool cover -html=coverage.out -o coverage.html

# 出力例
# ok      myapp/service  0.123s  coverage: 78.5% of statements
```

```makefile
# Makefile
.PHONY: test
test:
    go test ./... -cover -coverprofile=coverage.out
    go tool cover -func=coverage.out | grep total

.PHONY: test-ci
test-ci:
    go test ./... -coverprofile=coverage.out
    @coverage=$$(go tool cover -func=coverage.out | grep total | awk '{print $$3}' | tr -d '%'); \
    if [ "$${coverage%.*}" -lt 80 ]; then echo "Coverage $$coverage% < 80%"; exit 1; fi
```

**ポイント：**
- カバレッジ100%が目標ではない — 重要なビジネスロジックを優先してテストする
- `Missing` 列（Python）や `-html` レポート（Go）でテストされていない行を確認する
- CIでカバレッジ閾値を設定してリグレッションを防ぐ

</details>

---

### 問題 6-7: インテグレーションテスト（実際のDBを使う）

**問題：** 実際のPostgreSQLを使ったインテグレーションテストを書いてください。docker-composeでテスト用DBを立ち上げることを想定してください。

<details>
<summary>解答</summary>

**Python**
```python
# tests/integration/test_server_repository.py
import os
import pytest
import uuid
from sqlalchemy import create_engine
from sqlalchemy.orm import Session
from models import Base, Server
from repository import ServerRepository

@pytest.fixture(scope="module")
def db_session():
    url = os.environ["TEST_DATABASE_URL"]
    engine = create_engine(url)
    Base.metadata.create_all(engine)
    with Session(engine) as session:
        yield session
    Base.metadata.drop_all(engine)

def test_create_and_get(db_session):
    repo = ServerRepository(db_session)
    server_id = str(uuid.uuid4())

    # 作成
    server = repo.create(id=server_id, name="test-server", ip_address="10.0.0.1", port=80)
    assert server.id == server_id

    # 取得
    found = repo.get_by_id(server_id)
    assert found is not None
    assert found.name == "test-server"

    # 存在しないIDは None
    assert repo.get_by_id("non-existent") is None
```

```yaml
# docker-compose.test.yml
services:
  testdb:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
      POSTGRES_DB: testdb
    ports:
      - "5433:5432"  # 本番DBと別ポートで起動
```

```bash
# テスト実行スクリプト
docker-compose -f docker-compose.test.yml up -d
sleep 2  # DBの起動を待つ
TEST_DATABASE_URL="postgresql://test:test@localhost:5433/testdb" pytest tests/integration/
docker-compose -f docker-compose.test.yml down
```

**Go**
```go
//go:build integration

package repository_test

import (
    "os"
    "testing"
    "database/sql"
)

func TestServerRepository_Integration(t *testing.T) {
    dbURL := os.Getenv("TEST_DATABASE_URL")
    if dbURL == "" {
        t.Skip("TEST_DATABASE_URL not set, skipping integration test")
    }
    db, err := sql.Open("postgres", dbURL)
    if err != nil {
        t.Fatal(err)
    }
    defer db.Close()

    repo := NewDBRepository(db)

    // 作成テスト
    err = repo.Create(Server{ID: "test-1", Name: "test-server", IPAddress: "10.0.0.1", Port: 80})
    if err != nil {
        t.Fatal(err)
    }

    // 取得テスト
    s, err := repo.GetByID("test-1")
    if err != nil || s.Name != "test-server" {
        t.Errorf("GetByID failed: %v, %v", s, err)
    }

    // クリーンアップ
    db.Exec("DELETE FROM servers WHERE id = 'test-1'")
}
```

```bash
# インテグレーションテストのみ実行
go test -tags integration ./...
```

**ポイント：**
- インテグレーションテストはユニットテストより遅い — CIで分けて実行するのが一般的
- `//go:build integration` ビルドタグで通常の `go test` では実行されないようにできる
- `t.Skip` で環境変数未設定時はスキップ → ローカル環境を汚さない

</details>

---

### 問題 6-8: ベンチマークテスト

**問題：** `classify_status` 関数のベンチマークテストを書き、パフォーマンスを計測してください。

<details>
<summary>解答</summary>

**Python（pytest-benchmark）**
```python
# pip install pytest-benchmark
def test_classify_status_benchmark(benchmark):
    result = benchmark(classify_status, 200)
    assert result == "success"

# 実行: pytest --benchmark-only -v
# 出力例:
# Name                    Min       Max     Mean   StdDev  Rounds
# test_classify_status   234ns    890ns    256ns    45ns  100000
```

**Go**
```go
// status_test.go
func BenchmarkClassifyStatus(b *testing.B) {
    // b.N 回だけ実行してパフォーマンス計測
    for i := 0; i < b.N; i++ {
        classifyStatus(200)
    }
}

// 並行ベンチマーク
func BenchmarkClassifyStatusParallel(b *testing.B) {
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            classifyStatus(200)
        }
    })
}

// 実行: go test -bench=. -benchmem
// 出力例:
// BenchmarkClassifyStatus-8     500000000    2.34 ns/op    0 B/op    0 allocs/op
```

**ポイント：**
- `-benchmem` フラグでメモリアロケーション数も計測できる
- `allocs/op` が多い関数はGCプレッシャーが高い — ホットパスでは特に注意
- ベンチマークは改善前後で比較して初めて意味がある

</details>

---

### 問題 6-9: テストダブル（スパイ）

**問題：** 外部メールサービスへの通知関数をテストする際に、実際にメールを送らずに「何回呼ばれたか」「どんな引数で呼ばれたか」を記録するスパイを実装してください。

<details>
<summary>解答</summary>

**Python**
```python
from dataclasses import dataclass, field

@dataclass
class EmailSpy:
    """実際にメールを送らずに呼び出しを記録するスパイ"""
    sent_emails: list[dict] = field(default_factory=list)

    def send(self, to: str, subject: str, body: str) -> None:
        self.sent_emails.append({"to": to, "subject": subject, "body": body})

    @property
    def call_count(self) -> int:
        return len(self.sent_emails)

def test_alert_sends_email():
    spy = EmailSpy()
    user_service = UserService(email_notifier=spy)

    user_service.register_user("user@example.com", "password")

    assert spy.call_count == 1
    assert spy.sent_emails[0]["to"] == "user@example.com"
    assert "welcome" in spy.sent_emails[0]["subject"].lower()
```

**Go**
```go
type EmailSpy struct {
    SentEmails []EmailMessage
}

type EmailMessage struct {
    To      string
    Subject string
    Body    string
}

func (s *EmailSpy) Send(to, subject, body string) error {
    s.SentEmails = append(s.SentEmails, EmailMessage{to, subject, body})
    return nil
}

func TestRegisterUserSendsEmail(t *testing.T) {
    spy := &EmailSpy{}
    svc := NewUserService(spy)

    err := svc.RegisterUser("user@example.com", "password")
    if err != nil {
        t.Fatal(err)
    }

    if len(spy.SentEmails) != 1 {
        t.Errorf("expected 1 email, got %d", len(spy.SentEmails))
    }
    if spy.SentEmails[0].To != "user@example.com" {
        t.Errorf("wrong recipient: %s", spy.SentEmails[0].To)
    }
}
```

**ポイント：**
- スタブ（固定値返却）・モック（期待値検証）・スパイ（呼び出し記録）の違いを理解する
- スパイは「副作用を持つ関数が正しく呼ばれたか」をテストするのに適している
- 外部サービス（メール、SMS、Slack）のテストに特に有効

</details>
