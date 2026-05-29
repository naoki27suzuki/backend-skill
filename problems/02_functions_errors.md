# 2. 関数・エラーハンドリング

> **インフラ視点の補足**  
> シェルスクリプトでは `$?` で終了コードを確認してエラー処理を書きますが、バックエンド開発では「エラーを値として返す」か「例外を投げる」かの2つのアプローチがあります。Go は前者、Python は後者がメインです。

---

### 問題 2-1: 関数の基本とデフォルト引数

**問題：** URLを構築する関数 `build_url(host, port=80, scheme="http")` を実装してください。

<details>
<summary>解答</summary>

**Python**
```python
def build_url(host: str, port: int = 80, scheme: str = "http") -> str:
    return f"{scheme}://{host}:{port}"

print(build_url("example.com"))                           # http://example.com:80
print(build_url("example.com", 443, "https"))             # https://example.com:443
print(build_url("example.com", scheme="https", port=443)) # キーワード引数
```

**Go**
```go
// Goにはデフォルト引数がないため、オプション構造体パターンを使う
package main

import "fmt"

type URLOptions struct {
    Port   int
    Scheme string
}

func buildURL(host string, opts URLOptions) string {
    if opts.Port == 0 {
        opts.Port = 80
    }
    if opts.Scheme == "" {
        opts.Scheme = "http"
    }
    return fmt.Sprintf("%s://%s:%d", opts.Scheme, host, opts.Port)
}

func main() {
    fmt.Println(buildURL("example.com", URLOptions{}))
    fmt.Println(buildURL("example.com", URLOptions{Port: 443, Scheme: "https"}))
}
```

**ポイント：**
- Go にはデフォルト引数がない → ゼロ値チェックか Options パターンで対応
- Python のキーワード引数は可読性が高く、引数が多い関数で特に有効

</details>

---

### 問題 2-2: 複数戻り値

**問題：** 2つの整数を受け取り、商と余りをまとめて返す関数 `divide(a, b)` を実装してください。`b=0` の場合はエラーを返してください。

<details>
<summary>解答</summary>

**Python**
```python
def divide(a: int, b: int) -> tuple[int, int]:
    if b == 0:
        raise ValueError("ゼロ除算は許可されていません")
    return a // b, a % b

quotient, remainder = divide(17, 5)
print(f"商: {quotient}, 余り: {remainder}")  # 商: 3, 余り: 2

# タプルをアンパックしない場合
result = divide(17, 5)
print(result)  # (3, 2)
```

**Go**
```go
package main

import (
    "errors"
    "fmt"
)

func divide(a, b int) (int, int, error) {
    if b == 0 {
        return 0, 0, errors.New("ゼロ除算は許可されていません")
    }
    return a / b, a % b, nil
}

func main() {
    quotient, remainder, err := divide(17, 5)
    if err != nil {
        fmt.Printf("エラー: %v\n", err)
        return
    }
    fmt.Printf("商: %d, 余り: %d\n", quotient, remainder)

    // エラーケース
    _, _, err = divide(10, 0)
    if err != nil {
        fmt.Printf("エラー: %v\n", err) // エラー: ゼロ除算は許可されていません
    }
}
```

**ポイント：**
- Go の複数戻り値は言語仕様 — `(value, error)` パターンが慣用句
- Python はタプルで複数値を返すが、Go は真の複数戻り値
- `_` で不要な戻り値を捨てる（`_, _, err = divide(10, 0)` のように）

</details>

---

### 問題 2-3: 可変長引数

**問題：** 任意の数のサーバー名を受け取り、それぞれにpingを送ったと仮定してオンライン/オフラインをランダムに出力する関数を実装してください。

<details>
<summary>解答</summary>

**Python**
```python
import random

def ping_servers(*servers: str) -> dict[str, bool]:
    results = {}
    for server in servers:
        is_online = random.choice([True, False])
        status = "online" if is_online else "offline"
        print(f"  {server}: {status}")
        results[server] = is_online
    return results

# 可変長引数
results = ping_servers("web-01", "web-02", "db-01")
print(results)

# リストを展開して渡す
servers = ["web-01", "web-02", "db-01"]
ping_servers(*servers)
```

**Go**
```go
package main

import (
    "fmt"
    "math/rand"
)

func pingServers(servers ...string) map[string]bool {
    results := make(map[string]bool)
    for _, server := range servers {
        isOnline := rand.Intn(2) == 1
        status := "offline"
        if isOnline {
            status = "online"
        }
        fmt.Printf("  %s: %s\n", server, status)
        results[server] = isOnline
    }
    return results
}

func main() {
    // 可変長引数で呼び出し
    pingServers("web-01", "web-02", "db-01")

    // スライスを展開して渡す
    servers := []string{"web-01", "web-02", "db-01"}
    pingServers(servers...)  // ... で展開
}
```

**ポイント：**
- Python は `*args`、Go は `...Type` で可変長引数を定義
- スライスを展開して渡すとき Python は `*list`、Go は `slice...`
- 可変長引数は内部ではスライスとして扱われる

</details>

---

### 問題 2-4: 基本的なエラーハンドリング

**問題：** ファイルを読み込み内容を返す関数を書いてください。ファイルが存在しない場合・権限がない場合を適切にエラー処理してください。

<details>
<summary>解答</summary>

**Python**
```python
def read_config(filepath: str) -> str:
    try:
        with open(filepath, "r") as f:
            return f.read()
    except FileNotFoundError:
        raise FileNotFoundError(f"設定ファイルが見つかりません: {filepath}")
    except PermissionError:
        raise PermissionError(f"ファイルの読み取り権限がありません: {filepath}")

try:
    content = read_config("/etc/myapp/config.yaml")
    print(content)
except FileNotFoundError as e:
    print(f"エラー: {e}")
except PermissionError as e:
    print(f"権限エラー: {e}")
```

**Go**
```go
package main

import (
    "fmt"
    "os"
)

func readConfig(filepath string) (string, error) {
    data, err := os.ReadFile(filepath)
    if err != nil {
        return "", fmt.Errorf("設定ファイルの読み込み失敗 %s: %w", filepath, err)
    }
    return string(data), nil
}

func main() {
    content, err := readConfig("/etc/myapp/config.yaml")
    if err != nil {
        fmt.Printf("エラー: %v\n", err)
        return
    }
    fmt.Println(content)
}
```

**ポイント：**
- Go はエラーを戻り値として返す（`value, error` の2値返却がイディオム）
- `fmt.Errorf("...: %w", err)` の `%w` はエラーをラップして呼び出しスタックを保持
- **インフラ比喩：** Go のエラー処理は `set -e` + `||` チェーンに近い感覚

</details>

---

### 問題 2-5: カスタムエラー型

**問題：** `ValidationError`（バリデーション失敗）と `NotFoundError`（リソース未存在）の2種類のカスタムエラーを定義してください。エラーの種類によって異なるHTTPステータスコードを返す関数も実装してください。

<details>
<summary>解答</summary>

**Python**
```python
class AppError(Exception):
    pass

class ValidationError(AppError):
    def __init__(self, field: str, message: str):
        self.field = field
        self.message = message
        super().__init__(f"Validation failed on '{field}': {message}")

class NotFoundError(AppError):
    def __init__(self, resource: str, id: str):
        self.resource = resource
        self.id = id
        super().__init__(f"{resource} with id '{id}' not found")

def error_to_status(e: Exception) -> int:
    if isinstance(e, ValidationError):
        return 400
    if isinstance(e, NotFoundError):
        return 404
    return 500

try:
    raise ValidationError("email", "メールアドレスの形式が不正です")
except AppError as e:
    print(f"HTTP {error_to_status(e)}: {e}")
```

**Go**
```go
package main

import (
    "errors"
    "fmt"
)

type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("Validation failed on '%s': %s", e.Field, e.Message)
}

type NotFoundError struct {
    Resource string
    ID       string
}

func (e *NotFoundError) Error() string {
    return fmt.Sprintf("%s with id '%s' not found", e.Resource, e.ID)
}

func errorToStatus(err error) int {
    var valErr *ValidationError
    var notFound *NotFoundError
    switch {
    case errors.As(err, &valErr):
        return 400
    case errors.As(err, &notFound):
        return 404
    default:
        return 500
    }
}

func main() {
    err := &ValidationError{Field: "email", Message: "メールアドレスの形式が不正です"}
    fmt.Printf("HTTP %d: %v\n", errorToStatus(err), err)
}
```

**ポイント：**
- Go のカスタムエラーは `Error() string` メソッドを持つ `error` インターフェースを実装する
- `errors.As` で型アサーションを行うのが Go の推奨イディオム
- エラーの種類をHTTPステータスに変換するのはAPIサーバーの基本パターン

</details>

---

### 問題 2-6: エラーのラップとアンラップ

**問題：** DB操作が失敗したエラーをサービス層でラップし、呼び出し元でオリジナルのエラーを取り出せるようにしてください。

<details>
<summary>解答</summary>

**Python**
```python
class DBError(Exception):
    pass

class ServiceError(Exception):
    def __init__(self, message: str, cause: Exception):
        self.cause = cause
        super().__init__(f"{message}: {cause}")

def fetch_from_db(id: str) -> dict:
    raise DBError("connection refused")  # DB接続失敗を模擬

def get_user(user_id: str) -> dict:
    try:
        return fetch_from_db(user_id)
    except DBError as e:
        raise ServiceError("ユーザー取得に失敗しました", e) from e

try:
    get_user("user-1")
except ServiceError as e:
    print(f"サービスエラー: {e}")
    print(f"原因: {e.__cause__}")  # オリジナルの DBError
    print(type(e.__cause__))       # <class '__main__.DBError'>
```

**Go**
```go
package main

import (
    "errors"
    "fmt"
)

type DBError struct {
    Op  string
    Err error
}

func (e *DBError) Error() string {
    return fmt.Sprintf("db error on %s: %v", e.Op, e.Err)
}

func (e *DBError) Unwrap() error { return e.Err }

func fetchFromDB(id string) error {
    return &DBError{Op: "SELECT", Err: fmt.Errorf("connection refused")}
}

func getUser(userID string) error {
    if err := fetchFromDB(userID); err != nil {
        return fmt.Errorf("ユーザー取得に失敗: %w", err)  // %w でラップ
    }
    return nil
}

func main() {
    err := getUser("user-1")
    fmt.Println(err) // ユーザー取得に失敗: db error on SELECT: connection refused

    // ラップされた元のエラーを取り出す
    var dbErr *DBError
    if errors.As(err, &dbErr) {
        fmt.Printf("DBエラー操作: %s\n", dbErr.Op) // SELECT
    }

    // errors.Is でエラーチェーンを検索
    rootErr := fmt.Errorf("connection refused")
    wrapped := fmt.Errorf("layer1: %w", fmt.Errorf("layer2: %w", rootErr))
    fmt.Println(errors.Is(wrapped, rootErr)) // true
}
```

**ポイント：**
- `%w` でエラーをラップすると `errors.Is` / `errors.As` でチェーンを辿れる
- `Unwrap() error` メソッドを実装することでカスタム型もチェーンに参加できる
- エラーのラップはデバッグ時のスタックトレースの代替 — どこで失敗したかを文脈で伝える

</details>

---

### 問題 2-7: defer / finally による後処理

**問題：** ファイルを開いて処理する関数で、処理が正常終了しても例外が起きても必ずファイルを閉じるようにしてください。

<details>
<summary>解答</summary>

**Python**
```python
def process_log_file(filepath: str) -> int:
    f = open(filepath, "r")
    try:
        lines = f.readlines()
        # 何らかの処理
        return len(lines)
    finally:
        f.close()  # 例外が起きても必ず実行される
        print("ファイルをクローズしました")

# より Pythonic な書き方（推奨）
def process_log_file_v2(filepath: str) -> int:
    with open(filepath, "r") as f:  # with 文が自動的にクローズ
        lines = f.readlines()
        return len(lines)
```

**Go**
```go
package main

import (
    "bufio"
    "fmt"
    "os"
)

func processLogFile(filepath string) (int, error) {
    f, err := os.Open(filepath)
    if err != nil {
        return 0, fmt.Errorf("ファイルを開けません: %w", err)
    }
    defer f.Close()  // 関数終了時に必ず実行される（例外/エラーに関わらず）

    count := 0
    scanner := bufio.NewScanner(f)
    for scanner.Scan() {
        count++
    }
    return count, scanner.Err()
}

func main() {
    // defer は LIFO（後入れ先出し）で実行される
    fmt.Println("start")
    defer fmt.Println("defer 1")
    defer fmt.Println("defer 2")
    fmt.Println("end")
    // 出力: start → end → defer 2 → defer 1
}
```

**ポイント：**
- Go の `defer` は Python の `finally` に近いが、関数スコープで動く
- `defer f.Close()` はファイルを開いた直後に書く — 忘れ防止の慣用句
- Python の `with` 文がGo の `defer` の代替として使えるが、Goは明示的な `defer`
- **インフラ比喩：** `trap EXIT` でシグナルを捕捉してクリーンアップするシェルスクリプトと同じ考え方

</details>

---

### 問題 2-8: panic / recover（Goのみ）と例外の再スロー

**問題：** 想定外の状態（プログラムのバグ）で `panic` を起こし、それを `recover` で捕捉してログを残しながら安全に処理を続けるミドルウェアを実装してください。

<details>
<summary>解答</summary>

**Python**
```python
import traceback
import logging

logger = logging.getLogger(__name__)

def safe_execute(func, *args, **kwargs):
    """例外をキャッチしてログに残しつつ None を返す"""
    try:
        return func(*args, **kwargs)
    except Exception as e:
        logger.error(f"予期しないエラー: {e}\n{traceback.format_exc()}")
        return None

def buggy_function():
    raise RuntimeError("予期しないバグ！")

result = safe_execute(buggy_function)
print(result)  # None（クラッシュしない）
```

**Go**
```go
package main

import (
    "fmt"
    "log/slog"
    "net/http"
    "runtime/debug"
)

// panicをrecoverして500を返すHTTPミドルウェア
func recoveryMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if rec := recover(); rec != nil {
                // スタックトレースをログに記録
                slog.Error("panic recovered",
                    "panic", rec,
                    "stack", string(debug.Stack()),
                    "path", r.URL.Path,
                )
                http.Error(w, "Internal Server Error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}

func buggyHandler(w http.ResponseWriter, r *http.Request) {
    // 意図的な panic（バグを再現）
    var s []string
    _ = s[0]  // index out of range → panic
}

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("/buggy", buggyHandler)
    http.ListenAndServe(":8080", recoveryMiddleware(mux))
}
```

**ポイント：**
- Go の `panic` はプログラムのバグ（配列の範囲外アクセスなど）に使う — 通常のエラー処理には使わない
- `recover()` は `defer` の中でのみ有効
- HTTPサーバーでは panic recovery ミドルウェアを必ず入れる — 1リクエストのpanicでサーバー全体がダウンするのを防ぐ

</details>

---

### 問題 2-9: 高階関数・クロージャ

**問題：** リクエスト処理をラップして「実行時間を計測してログ出力する」デコレーター/ミドルウェア関数を実装してください。

<details>
<summary>解答</summary>

**Python**
```python
import time
import functools
from typing import Callable

def measure_time(func: Callable) -> Callable:
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        elapsed = time.time() - start
        print(f"[{func.__name__}] {elapsed:.3f}s")
        return result
    return wrapper

@measure_time
def fetch_data(url: str) -> dict:
    time.sleep(0.1)
    return {"status": "ok"}

fetch_data("https://api.example.com/data")
# [fetch_data] 0.100s
```

**Go**
```go
package main

import (
    "fmt"
    "time"
)

func measureTime(name string, fn func() error) error {
    start := time.Now()
    err := fn()
    fmt.Printf("[%s] %v\n", name, time.Since(start))
    return err
}

func fetchData(url string) error {
    time.Sleep(100 * time.Millisecond)
    fmt.Printf("fetched: %s\n", url)
    return nil
}

func main() {
    measureTime("fetchData", func() error {
        return fetchData("https://api.example.com/data")
    })
}
```

**ポイント：**
- Python のデコレーターはAOPに近い横断的関心事の分離に使える
- Go にはデコレーター構文はないが、クロージャで同等のことが可能
- **実務での使いどころ：** ログ、認証チェック、レート制限などのミドルウェア

</details>

---

### 問題 2-10: 関数型プログラミングパターン（map / filter / reduce）

**問題：** サーバーリストに対して以下の処理をそれぞれ実装してください。
1. 全サーバーのエンドポイント文字列のリストを生成（map）
2. ポート80/443のサーバーだけ抽出（filter）
3. 全サーバーのポート番号の合計を計算（reduce）

<details>
<summary>解答</summary>

**Python**
```python
from dataclasses import dataclass
from functools import reduce

@dataclass
class Server:
    name: str
    ip: str
    port: int

servers = [
    Server("web-01", "10.0.0.1", 80),
    Server("web-02", "10.0.0.2", 443),
    Server("api-01", "10.0.0.3", 8080),
    Server("db-01",  "10.0.0.4", 5432),
]

# map: エンドポイント文字列のリスト
endpoints = list(map(lambda s: f"{s.ip}:{s.port}", servers))
# リスト内包表記（より Pythonic）
endpoints = [f"{s.ip}:{s.port}" for s in servers]
print(endpoints)  # ['10.0.0.1:80', '10.0.0.2:443', ...]

# filter: ポート80/443のサーバー
web_servers = list(filter(lambda s: s.port in (80, 443), servers))
web_servers = [s for s in servers if s.port in (80, 443)]
print([s.name for s in web_servers])  # ['web-01', 'web-02']

# reduce: ポート番号の合計
total_ports = reduce(lambda acc, s: acc + s.port, servers, 0)
total_ports = sum(s.port for s in servers)
print(total_ports)  # 80 + 443 + 8080 + 5432 = 14035
```

**Go**
```go
package main

import "fmt"

type Server struct {
    Name string
    IP   string
    Port int
}

// Go に標準の map/filter/reduce はないため自前で実装
func mapServers(servers []Server, fn func(Server) string) []string {
    result := make([]string, len(servers))
    for i, s := range servers {
        result[i] = fn(s)
    }
    return result
}

func filterServers(servers []Server, fn func(Server) bool) []Server {
    var result []Server
    for _, s := range servers {
        if fn(s) {
            result = append(result, s)
        }
    }
    return result
}

func reduceServers(servers []Server, initial int, fn func(int, Server) int) int {
    acc := initial
    for _, s := range servers {
        acc = fn(acc, s)
    }
    return acc
}

func main() {
    servers := []Server{
        {"web-01", "10.0.0.1", 80},
        {"web-02", "10.0.0.2", 443},
        {"api-01", "10.0.0.3", 8080},
        {"db-01", "10.0.0.4", 5432},
    }

    endpoints := mapServers(servers, func(s Server) string {
        return fmt.Sprintf("%s:%d", s.IP, s.Port)
    })
    fmt.Println(endpoints)

    webServers := filterServers(servers, func(s Server) bool {
        return s.Port == 80 || s.Port == 443
    })
    fmt.Println(len(webServers)) // 2

    totalPorts := reduceServers(servers, 0, func(acc int, s Server) int {
        return acc + s.Port
    })
    fmt.Println(totalPorts) // 14035
}
```

**ポイント：**
- Go 1.21+ では `slices` パッケージで一部の操作が標準化された（Go 1.23+では更に充実）
- Python のリスト内包表記は可読性が高く `map` / `filter` より推奨されることが多い
- ジェネリクス（Go 1.18+）を使えばより汎用的な `Map[T, U]` を定義できる

</details>
