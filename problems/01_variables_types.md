# 1. 変数・型・制御構造

> **インフラ視点の補足**  
> シェルスクリプトでは変数は基本的にすべて文字列ですが、バックエンド言語では型が厳密に管理されます。型ミスマッチは実行前（Goはコンパイル時）か実行時にエラーになるため、バグを早期発見できます。

---

### 問題 1-1: 基本的な変数宣言と型

**問題：** 以下の値を適切な型で宣言してください。
- サーバー名: `"web-01"`
- ポート番号: `8080`
- HTTPS有効フラグ: `true`
- レスポンス時間（秒）: `0.123`

<details>
<summary>解答</summary>

**Python**
```python
server_name: str = "web-01"
port: int = 8080
https_enabled: bool = True
response_time: float = 0.123

# Python は型アノテーションは任意だが、書くことで可読性・IDE補完が向上する
# 型チェックは mypy などの静的解析ツールで行う
```

**Go**
```go
package main

var serverName string = "web-01"
var port int = 8080
var httpsEnabled bool = true
var responseTime float64 = 0.123

// 短縮記法（関数内のみ）
func main() {
    serverName := "web-01"   // 型推論
    port := 8080
    httpsEnabled := true
    responseTime := 0.123
    _ = serverName; _ = port; _ = httpsEnabled; _ = responseTime
}
```

**ポイント：**
- Go はコンパイル時に型チェックされる → 型ミスは本番前に検出できる
- Python の型アノテーションは実行時には強制されない（mypy が必要）
- Go の `:=` は「宣言 + 初期化」を同時に行う短縮構文（関数内限定）

</details>

---

### 問題 1-2: 定数

**問題：** 以下の定数を定義してください。
- HTTPのデフォルトポート: `80`
- HTTPSのデフォルトポート: `443`
- アプリ名: `"MyApp"`
- バージョン: `"1.0.0"`

<details>
<summary>解答</summary>

**Python**
```python
HTTP_PORT: int = 80
HTTPS_PORT: int = 443
APP_NAME: str = "MyApp"
VERSION: str = "1.0.0"

# Python に const キーワードはない
# 慣習として大文字スネークケースで定数を表す
# 変更を完全に防ぎたいなら Final を使う
from typing import Final

HTTP_PORT: Final[int] = 80
```

**Go**
```go
package main

const (
    HTTPPort  = 80
    HTTPSPort = 443
    AppName   = "MyApp"
    Version   = "1.0.0"
)

// iota で連番定数（enumの代替）
type Environment int

const (
    Development Environment = iota  // 0
    Staging                         // 1
    Production                      // 2
)
```

**ポイント：**
- Go の `const` は真の定数 — 代入不可でコンパイル時に確定する
- Python には言語レベルの定数がない — `Final` アノテーション + 慣習で表現する
- `iota` は Go 独自の連番生成 — 環境やステータスの enum として使う

</details>

---

### 問題 1-3: 配列・スライス・リスト

**問題：** サーバーリスト `["web-01", "web-02", "db-01"]` を作成し、
- 要素数を出力
- 最初と最後の要素を出力
- 新しいサーバー `"cache-01"` を追加
- `"web-02"` を削除

<details>
<summary>解答</summary>

**Python**
```python
servers = ["web-01", "web-02", "db-01"]

print(len(servers))      # 3
print(servers[0])        # web-01
print(servers[-1])       # db-01

# 追加
servers.append("cache-01")
print(servers)           # ['web-01', 'web-02', 'db-01', 'cache-01']

# 削除（値指定）
servers.remove("web-02")
print(servers)           # ['web-01', 'db-01', 'cache-01']

# スライス（部分取り出し）
print(servers[1:3])      # ['db-01', 'cache-01']
```

**Go**
```go
package main

import "fmt"

func main() {
    servers := []string{"web-01", "web-02", "db-01"}

    fmt.Println(len(servers))    // 3
    fmt.Println(servers[0])      // web-01
    fmt.Println(servers[len(servers)-1]) // db-01

    // 追加
    servers = append(servers, "cache-01")
    fmt.Println(servers)         // [web-01 web-02 db-01 cache-01]

    // 削除（インデックス指定でスライスを再構築）
    target := "web-02"
    for i, s := range servers {
        if s == target {
            servers = append(servers[:i], servers[i+1:]...)
            break
        }
    }
    fmt.Println(servers)         // [web-01 db-01 cache-01]
}
```

**ポイント：**
- Go のスライスは可変長配列 — `append` で拡張する（内部でメモリ再確保が起きる場合がある）
- Go に `remove` 相当のメソッドはない — スライスの再構築で実現する
- Python の `-1` インデックスは末尾要素を表す（Go では `len-1` と書く）

</details>

---

### 問題 1-4: マップ（辞書）

**問題：** 各サーバーのポートマップ `{"web-01": 80, "web-02": 80, "db-01": 5432}` を作成し、
- 全エントリを出力
- `"db-01"` のポートを `5433` に更新
- `"cache-01": 6379` を追加
- 存在しないキー `"unknown"` へのアクセスを安全に処理

<details>
<summary>解答</summary>

**Python**
```python
port_map = {"web-01": 80, "web-02": 80, "db-01": 5432}

# 全エントリ出力
for host, port in port_map.items():
    print(f"{host}: {port}")

# 更新
port_map["db-01"] = 5433

# 追加
port_map["cache-01"] = 6379

# 安全なアクセス
port = port_map.get("unknown", 0)  # 存在しなければ 0
print(port)  # 0

# 存在チェック
if "unknown" not in port_map:
    print("ホストが見つかりません")
```

**Go**
```go
package main

import "fmt"

func main() {
    portMap := map[string]int{
        "web-01": 80,
        "web-02": 80,
        "db-01":  5432,
    }

    // 全エントリ出力（順序は不定）
    for host, port := range portMap {
        fmt.Printf("%s: %d\n", host, port)
    }

    // 更新・追加（同じ構文）
    portMap["db-01"] = 5433
    portMap["cache-01"] = 6379

    // 安全なアクセス（ok パターン）
    port, ok := portMap["unknown"]
    if !ok {
        fmt.Println("ホストが見つかりません")
    }
    _ = port

    // キーの削除
    delete(portMap, "web-02")
}
```

**ポイント：**
- Go のマップは順序保証なし — 出力順が毎回変わる可能性がある
- Go の `value, ok := map[key]` パターンで存在確認と値取得を同時に行う
- Python の `dict.get(key, default)` がGo の `ok` パターンに対応する

</details>

---

### 問題 1-5: 構造体 / クラス

**問題：** サーバー情報（名前・IPアドレス・ポート・稼働中かどうか）を表すデータ構造を定義し、エンドポイント文字列を返すメソッドを追加してください。

<details>
<summary>解答</summary>

**Python**
```python
from dataclasses import dataclass, field
from typing import Optional

@dataclass
class Server:
    name: str
    ip_address: str
    port: int
    is_running: bool = False
    tags: list[str] = field(default_factory=list)

    def endpoint(self) -> str:
        return f"{self.ip_address}:{self.port}"

    def __str__(self) -> str:
        status = "running" if self.is_running else "stopped"
        return f"{self.name} ({self.endpoint()}) [{status}]"

# 使用例
web = Server(name="web-01", ip_address="10.0.0.1", port=80, tags=["prod", "web"])
print(web.endpoint())  # 10.0.0.1:80
print(web)             # web-01 (10.0.0.1:80) [stopped]
```

**Go**
```go
package main

import "fmt"

type Server struct {
    Name      string
    IPAddress string
    Port      int
    IsRunning bool
    Tags      []string
}

func (s Server) Endpoint() string {
    return fmt.Sprintf("%s:%d", s.IPAddress, s.Port)
}

func (s Server) String() string {
    status := "stopped"
    if s.IsRunning {
        status = "running"
    }
    return fmt.Sprintf("%s (%s) [%s]", s.Name, s.Endpoint(), status)
}

func main() {
    web := Server{
        Name:      "web-01",
        IPAddress: "10.0.0.1",
        Port:      80,
        Tags:      []string{"prod", "web"},
    }
    fmt.Println(web.Endpoint()) // 10.0.0.1:80
    fmt.Println(web)            // web-01 (10.0.0.1:80) [stopped]
}
```

**ポイント：**
- Go に「クラス」はなく `struct` + メソッドで表現する
- `String() string` メソッドを実装すると `fmt.Println` で自動的に呼ばれる（Python の `__str__` と同じ）
- `field(default_factory=list)` はミュータブルなデフォルト値のためのPython慣用句

</details>

---

### 問題 1-6: 制御構造（if / switch）

**問題：** HTTPステータスコードを受け取り、`2xx` → `"success"`、`4xx` → `"client error"`、`5xx` → `"server error"`、それ以外 → `"unknown"` を返す関数を書いてください。

<details>
<summary>解答</summary>

**Python**
```python
def classify_status(code: int) -> str:
    if 200 <= code < 300:
        return "success"
    elif 400 <= code < 500:
        return "client error"
    elif 500 <= code < 600:
        return "server error"
    else:
        return "unknown"

# Python 3.10+ の match 文
def classify_status_match(code: int) -> str:
    match code:
        case c if 200 <= c < 300:
            return "success"
        case c if 400 <= c < 500:
            return "client error"
        case c if 500 <= c < 600:
            return "server error"
        case _:
            return "unknown"
```

**Go**
```go
func classifyStatus(code int) string {
    switch {
    case code >= 200 && code < 300:
        return "success"
    case code >= 400 && code < 500:
        return "client error"
    case code >= 500 && code < 600:
        return "server error"
    default:
        return "unknown"
    }
}
```

**ポイント：**
- Go の `switch` は式なしで `if-else` チェーンの代わりに使える（可読性が上がる）
- Go の `switch` はデフォルトで `break` — Python の `match` と同じく各 case は独立している

</details>

---

### 問題 1-7: ループとイテレーション

**問題：** サーバーリストをループして、ポート80のサーバーだけを抽出した新しいリストを作ってください。また、インデックスとともに全サーバーを出力してください。

<details>
<summary>解答</summary>

**Python**
```python
servers = [
    {"name": "web-01", "port": 80},
    {"name": "web-02", "port": 443},
    {"name": "api-01", "port": 80},
    {"name": "db-01",  "port": 5432},
]

# インデックス付き出力
for i, s in enumerate(servers):
    print(f"{i}: {s['name']} ({s['port']})")

# ポート80のサーバーを抽出（リスト内包表記）
http_servers = [s for s in servers if s["port"] == 80]
print(http_servers)
# [{'name': 'web-01', 'port': 80}, {'name': 'api-01', 'port': 80}]

# filter() を使う場合
http_servers2 = list(filter(lambda s: s["port"] == 80, servers))
```

**Go**
```go
package main

import "fmt"

type Server struct {
    Name string
    Port int
}

func main() {
    servers := []Server{
        {"web-01", 80},
        {"web-02", 443},
        {"api-01", 80},
        {"db-01", 5432},
    }

    // インデックス付き出力
    for i, s := range servers {
        fmt.Printf("%d: %s (%d)\n", i, s.Name, s.Port)
    }

    // ポート80のサーバーを抽出
    var httpServers []Server
    for _, s := range servers {
        if s.Port == 80 {
            httpServers = append(httpServers, s)
        }
    }
    fmt.Println(httpServers) // [{web-01 80} {api-01 80}]
}
```

**ポイント：**
- Python のリスト内包表記はGoにない — Goは明示的なループで書く
- Go の `range` は配列・スライス・マップ・チャネル全てに使える
- `_` はインデックスが不要なとき、`i` は値が不要なときに使う（片方だけ必要な場合）

</details>

---

### 問題 1-8: 型変換と型アサーション

**問題：** 以下の型変換を実装してください。
- 文字列 `"8080"` を整数に変換（失敗した場合のエラー処理も）
- 整数 `443` を文字列に変換
- 浮動小数点 `99.9` を整数に変換（切り捨て）

<details>
<summary>解答</summary>

**Python**
```python
# 文字列 → 整数（失敗時例外）
try:
    port = int("8080")
    print(port, type(port))  # 8080 <class 'int'>
except ValueError as e:
    print(f"変換失敗: {e}")

# 整数 → 文字列
port_str = str(443)
print(port_str, type(port_str))  # 443 <class 'str'>

# float → int（切り捨て）
uptime = int(99.9)
print(uptime)  # 99

# float → int（四捨五入）
print(round(99.9))  # 100
```

**Go**
```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    // 文字列 → 整数（失敗時エラー返却）
    port, err := strconv.Atoi("8080")
    if err != nil {
        fmt.Printf("変換失敗: %v\n", err)
    }
    fmt.Println(port) // 8080

    // 整数 → 文字列
    portStr := strconv.Itoa(443)
    fmt.Println(portStr) // "443"

    // より汎用的な変換
    port64, err := strconv.ParseInt("8080", 10, 64) // 基数10, 64bit
    fmt.Println(port64)

    // float → int（切り捨て）
    uptime := int(99.9)
    fmt.Println(uptime) // 99

    // int → float
    ratio := float64(uptime) / float64(100)
    fmt.Println(ratio) // 0.99
}
```

**ポイント：**
- Go の `strconv.Atoi` / `Itoa` は "ASCII to Integer" / "Integer to ASCII" の略
- Go は暗黙の型変換がない — `int(99.9)` のように明示的にキャストする
- Python の `int()` は例外を投げるが、Go の `strconv.Atoi` はエラーを返す

</details>

---

### 問題 1-9: nil / None の扱い

**問題：** サーバーを検索する関数を書いてください。見つかった場合はサーバーを返し、見つからない場合は `nil` / `None` を返します。呼び出し側でnilチェックを適切に行ってください。

<details>
<summary>解答</summary>

**Python**
```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class Server:
    name: str
    port: int

servers = [Server("web-01", 80), Server("db-01", 5432)]

def find_server(name: str) -> Optional[Server]:
    for s in servers:
        if s.name == name:
            return s
    return None  # 見つからなかった

# 呼び出し側
result = find_server("web-01")
if result is not None:
    print(f"見つかった: {result.name}:{result.port}")
else:
    print("見つからなかった")

# ウォルラス演算子（Python 3.8+）
if server := find_server("db-01"):
    print(f"ポート: {server.port}")
```

**Go**
```go
package main

import "fmt"

type Server struct {
    Name string
    Port int
}

var servers = []Server{{"web-01", 80}, {"db-01", 5432}}

func findServer(name string) *Server {
    for i := range servers {
        if servers[i].Name == name {
            return &servers[i]  // ポインタを返す
        }
    }
    return nil
}

func main() {
    result := findServer("web-01")
    if result != nil {
        fmt.Printf("見つかった: %s:%d\n", result.Name, result.Port)
    } else {
        fmt.Println("見つからなかった")
    }

    // nilポインタのデリファレンスは panic になる
    // result2 := findServer("unknown")
    // fmt.Println(result2.Name)  // panic!
}
```

**ポイント：**
- Go の `nil` はポインタ・スライス・マップ・インターフェースなどのゼロ値
- Go でポインタ返却は「存在しない」ことを表現する一般的なパターン
- `nil` チェックなしにポインタにアクセスすると `panic` — インフラ的には `NullPointerException` でサービスダウン

</details>

---

### 問題 1-10: インターフェース / ポリモーフィズム

**問題：** `Notifier` インターフェース（通知を送る）を定義し、`SlackNotifier` と `EmailNotifier` の2つの実装を作ってください。どちらの実装も同じ関数で扱えるようにしてください。

<details>
<summary>解答</summary>

**Python**
```python
from abc import ABC, abstractmethod

class Notifier(ABC):
    @abstractmethod
    def send(self, message: str) -> None:
        pass

class SlackNotifier(Notifier):
    def __init__(self, channel: str):
        self.channel = channel

    def send(self, message: str) -> None:
        print(f"[Slack #{self.channel}] {message}")

class EmailNotifier(Notifier):
    def __init__(self, address: str):
        self.address = address

    def send(self, message: str) -> None:
        print(f"[Email to {self.address}] {message}")

def alert(notifier: Notifier, message: str) -> None:
    notifier.send(message)

# どちらの実装も同じ関数で扱える
alert(SlackNotifier("#alerts"), "web-01 がダウンしました")
alert(EmailNotifier("ops@example.com"), "web-01 がダウンしました")
```

**Go**
```go
package main

import "fmt"

// インターフェース定義
type Notifier interface {
    Send(message string) error
}

type SlackNotifier struct {
    Channel string
}

func (s *SlackNotifier) Send(message string) error {
    fmt.Printf("[Slack #%s] %s\n", s.Channel, message)
    return nil
}

type EmailNotifier struct {
    Address string
}

func (e *EmailNotifier) Send(message string) error {
    fmt.Printf("[Email to %s] %s\n", e.Address, message)
    return nil
}

func alert(n Notifier, message string) {
    if err := n.Send(message); err != nil {
        fmt.Printf("通知失敗: %v\n", err)
    }
}

func main() {
    alert(&SlackNotifier{Channel: "alerts"}, "web-01 がダウンしました")
    alert(&EmailNotifier{Address: "ops@example.com"}, "web-01 がダウンしました")

    // スライスにまとめて一斉通知
    notifiers := []Notifier{
        &SlackNotifier{Channel: "alerts"},
        &EmailNotifier{Address: "ops@example.com"},
    }
    for _, n := range notifiers {
        n.Send("障害復旧しました")
    }
}
```

**ポイント：**
- Go のインターフェースは「暗黙的実装」— `implements` キーワードが不要
- メソッドセットが一致していれば自動的にインターフェースを満たす
- 複数の通知先に同じメッセージを送るパターンは実務でよく出てくる（Alertmanager的な発想）

</details>
