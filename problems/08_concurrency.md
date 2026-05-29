# 8. 並行処理・非同期

> **インフラ視点の補足**  
> 複数サーバーへの同時SSH接続や並列でのログ収集をスクリプトで書いたことがあれば、並行処理のメリットはイメージできます。バックエンドでは「複数のAPIを同時に呼んでレスポンスを合算する」「大量のリクエストを効率よくさばく」ときに必須です。

---

### 問題 8-1: 並行HTTPリクエスト

**問題：** 複数のサーバーに対して同時にヘルスチェックを行い、すべての結果をまとめて返す関数を実装してください。

<details>
<summary>解答</summary>

**Python（asyncio）**
```python
import asyncio
import httpx
from dataclasses import dataclass

@dataclass
class HealthResult:
    server: str
    is_healthy: bool
    error: str | None = None

async def check_health(client: httpx.AsyncClient, server: str) -> HealthResult:
    try:
        resp = await client.get(f"http://{server}/health", timeout=3.0)
        return HealthResult(server=server, is_healthy=resp.status_code == 200)
    except Exception as e:
        return HealthResult(server=server, is_healthy=False, error=str(e))

async def check_all_servers(servers: list[str]) -> list[HealthResult]:
    async with httpx.AsyncClient() as client:
        tasks = [check_health(client, s) for s in servers]
        return await asyncio.gather(*tasks)

results = asyncio.run(check_all_servers(["web-01:8080", "web-02:8080", "db-01:8080"]))
for r in results:
    print(f"{r.server}: {'OK' if r.is_healthy else f'NG ({r.error})'}")
```

**Go（goroutine + WaitGroup）**
```go
package main

import (
    "fmt"
    "net/http"
    "sync"
    "time"
)

type HealthResult struct {
    Server    string
    IsHealthy bool
    Err       error
}

func checkHealth(server string) HealthResult {
    client := &http.Client{Timeout: 3 * time.Second}
    resp, err := client.Get(fmt.Sprintf("http://%s/health", server))
    if err != nil {
        return HealthResult{Server: server, Err: err}
    }
    defer resp.Body.Close()
    return HealthResult{Server: server, IsHealthy: resp.StatusCode == http.StatusOK}
}

func checkAllServers(servers []string) []HealthResult {
    results := make([]HealthResult, len(servers))
    var wg sync.WaitGroup
    for i, server := range servers {
        wg.Add(1)
        go func(idx int, srv string) {
            defer wg.Done()
            results[idx] = checkHealth(srv)
        }(i, server)
    }
    wg.Wait()
    return results
}
```

**ポイント：**
- `asyncio.gather` は Python の非同期並行実行、`goroutine + WaitGroup` は Go の並行実行
- Go のゴルーチンは軽量（数KB）— 数万起動しても問題ない
- **インフラ比喩：** `ansible -f 10`（並列10で実行）と同じ概念

</details>

---

### 問題 8-2: ワーカープール（同時実行数の制限）

**問題：** 大量のサーバーチェックを同時実行数を制限しながら処理するワーカープールを実装してください（同時に最大5並行）。

<details>
<summary>解答</summary>

**Python（asyncio.Semaphore）**
```python
import asyncio
import httpx

async def check_all_with_pool(servers: list[str], max_workers: int = 5) -> list[HealthResult]:
    semaphore = asyncio.Semaphore(max_workers)

    async def limited_task(client: httpx.AsyncClient, server: str) -> HealthResult:
        async with semaphore:
            return await check_health(client, server)

    async with httpx.AsyncClient() as client:
        tasks = [limited_task(client, s) for s in servers]
        return await asyncio.gather(*tasks)
```

**Go（channel ワーカープール）**
```go
func checkAllWithPool(servers []string, maxWorkers int) []HealthResult {
    jobs := make(chan string, len(servers))
    results := make(chan HealthResult, len(servers))

    for range maxWorkers {
        go func() {
            for server := range jobs {
                results <- checkHealth(server)
            }
        }()
    }

    for _, s := range servers {
        jobs <- s
    }
    close(jobs)

    out := make([]HealthResult, 0, len(servers))
    for range servers {
        out = append(out, <-results)
    }
    return out
}
```

**ポイント：**
- セマフォ（Python）とワーカープール（Go）は同時実行数の制限という同じ問題を解く
- **インフラ比喩：** `xargs -P 5`（最大5並列）や `ansible -f 5` に相当
- Go の channel は「パイプ」— `jobs` に流し込み、`results` から受け取る

</details>

---

### 問題 8-3: タイムアウトとキャンセレーション

**問題：** 3秒以内に完了しなかった処理をキャンセルする仕組みを実装してください。

<details>
<summary>解答</summary>

**Python**
```python
import asyncio
import httpx

async def fetch_with_timeout(url: str, timeout: float = 3.0) -> dict:
    async with httpx.AsyncClient() as client:
        try:
            resp = await asyncio.wait_for(
                client.get(url),
                timeout=timeout,
            )
            return resp.json()
        except asyncio.TimeoutError:
            raise TimeoutError(f"{url} のリクエストが{timeout}秒でタイムアウトしました")

# 複数リクエストのいずれかがタイムアウトしても全体をキャンセル
async def fetch_all_or_cancel(urls: list[str]) -> list[dict]:
    async with asyncio.timeout(5.0):  # 全体で5秒以内
        tasks = [fetch_with_timeout(url) for url in urls]
        return await asyncio.gather(*tasks)
```

**Go（context.WithTimeout）**
```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "net/http"
    "time"
)

func fetchWithTimeout(url string, timeout time.Duration) (map[string]any, error) {
    ctx, cancel := context.WithTimeout(context.Background(), timeout)
    defer cancel()

    req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
    if err != nil {
        return nil, err
    }

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        // context.DeadlineExceeded でタイムアウトを判別
        if ctx.Err() == context.DeadlineExceeded {
            return nil, fmt.Errorf("request to %s timed out after %v", url, timeout)
        }
        return nil, err
    }
    defer resp.Body.Close()

    var result map[string]any
    return result, json.NewDecoder(resp.Body).Decode(&result)
}

// キャンセル可能なバックグラウンド処理
func longRunningTask(ctx context.Context) error {
    for {
        select {
        case <-ctx.Done():
            return ctx.Err() // キャンセルされた
        default:
            // 処理を続ける
            time.Sleep(100 * time.Millisecond)
        }
    }
}
```

**ポイント：**
- Go の `context.Context` はリクエストのライフサイクル全体で伝播させる
- `defer cancel()` を忘れるとリソースリークが起きる
- **インフラ比喩：** Nginx の `proxy_read_timeout` と同じ発想

</details>

---

### 問題 8-4: チャネルでのパイプライン処理

**問題：** サーバーリストを読み込み → ヘルスチェック → 結果をフィルタリング → レポート出力 という処理をGoのチャネルパイプラインで実装してください。

<details>
<summary>解答</summary>

**Go**
```go
package main

import (
    "fmt"
    "net/http"
    "time"
)

// ステージ1: サーバーリストをチャネルに流す
func generate(servers []string) <-chan string {
    out := make(chan string)
    go func() {
        defer close(out)
        for _, s := range servers {
            out <- s
        }
    }()
    return out
}

// ステージ2: ヘルスチェック
func checkHealthPipeline(in <-chan string) <-chan HealthResult {
    out := make(chan HealthResult)
    go func() {
        defer close(out)
        for server := range in {
            out <- checkHealth(server)
        }
    }()
    return out
}

// ステージ3: 異常なサーバーだけを通過させる
func filterUnhealthy(in <-chan HealthResult) <-chan HealthResult {
    out := make(chan HealthResult)
    go func() {
        defer close(out)
        for r := range in {
            if !r.IsHealthy {
                out <- r
            }
        }
    }()
    return out
}

// ステージ4: レポート出力（終端）
func report(in <-chan HealthResult) {
    for r := range in {
        fmt.Printf("ALERT: %s is down (err: %v)\n", r.Server, r.Err)
    }
}

func main() {
    servers := []string{"web-01:8080", "web-02:8080", "db-01:5432"}

    // パイプラインを組み立てる
    serverStream := generate(servers)
    checkStream  := checkHealthPipeline(serverStream)
    alertStream  := filterUnhealthy(checkStream)
    report(alertStream)
}
```

**Python での同等処理**
```python
import asyncio

async def pipeline(servers: list[str]):
    # asyncio の非同期ジェネレータでパイプラインを表現
    async def generate():
        for s in servers:
            yield s

    async def check(stream):
        async for server in stream:
            yield await check_health_async(server)

    async def filter_unhealthy(stream):
        async for result in stream:
            if not result.is_healthy:
                yield result

    async for alert in filter_unhealthy(check(generate())):
        print(f"ALERT: {alert.server} is down")

asyncio.run(pipeline(["web-01:8080", "web-02:8080"]))
```

**ポイント：**
- パイプラインパターンは Unix のパイプ（`|`）と同じ考え方
- 各ステージがゴルーチンで動くため、前後のステージが並行に動作する
- `close(out)` は「もうデータを流さない」というシグナル — `range in` がここで終わる

</details>

---

### 問題 8-5: Mutex とデータ競合

**問題：** カウンターを複数のゴルーチンから安全にインクリメントしてください。データ競合（race condition）が起きる例と、それを修正した例を両方実装してください。

<details>
<summary>解答</summary>

**Go**
```go
package main

import (
    "fmt"
    "sync"
    "sync/atomic"
)

// NG: データ競合あり（go test -race で検出される）
func badCounter() int {
    count := 0
    var wg sync.WaitGroup
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            count++ // 競合！読み込み・インクリメント・書き込みがアトミックでない
        }()
    }
    wg.Wait()
    return count // 1000 にならない場合がある
}

// OK1: Mutex で排他制御
func mutexCounter() int {
    var mu sync.Mutex
    count := 0
    var wg sync.WaitGroup
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            mu.Lock()
            count++
            mu.Unlock()
        }()
    }
    wg.Wait()
    return count // 必ず 1000
}

// OK2: atomic 操作（Mutexより高速）
func atomicCounter() int32 {
    var count int32
    var wg sync.WaitGroup
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            atomic.AddInt32(&count, 1)
        }()
    }
    wg.Wait()
    return count
}

func main() {
    fmt.Println(mutexCounter()) // 1000
    fmt.Println(atomicCounter()) // 1000
}
```

```bash
# データ競合の検出
go test -race ./...
# または
go run -race main.go
```

**Python**
```python
import threading

# Python の GIL（グローバルインタープリタロック）によりスレッドの純粋な競合は起きにくいが、
# I/Oバウンドなコードでは Lock が必要

count = 0
lock = threading.Lock()

def increment():
    global count
    with lock:
        count += 1

threads = [threading.Thread(target=increment) for _ in range(1000)]
for t in threads:
    t.start()
for t in threads:
    t.join()

print(count)  # 1000
```

**ポイント：**
- `-race` フラグはデータ競合を実行時に検出する — CI必須
- `atomic` は単純な整数操作に使う（Mutex より低コスト）
- Python の GIL は CPU バウンドな競合を防ぐが、I/O バウンドな処理は Lock が必要

</details>

---

### 問題 8-6: Pythonの asyncio 基礎（コルーチン・タスク）

**問題：** 以下の非同期処理を実装してください。
1. 3つの処理を並行実行してすべての完了を待つ
2. 複数のタスクのうち最初に完了したものだけを使う

<details>
<summary>解答</summary>

**Python**
```python
import asyncio

async def slow_task(name: str, seconds: float) -> str:
    await asyncio.sleep(seconds)
    print(f"{name} 完了 ({seconds}秒)")
    return f"result from {name}"

# 1. 全タスクの完了を待つ（gather）
async def run_all():
    results = await asyncio.gather(
        slow_task("task-A", 1.0),
        slow_task("task-B", 2.0),
        slow_task("task-C", 0.5),
    )
    # 0.5秒後: task-C完了
    # 1.0秒後: task-A完了
    # 2.0秒後: task-B完了（全体では2秒）
    print(results)

# 2. 最初に完了したものだけ使う（wait with FIRST_COMPLETED）
async def run_first_only():
    tasks = [
        asyncio.create_task(slow_task("task-A", 1.0)),
        asyncio.create_task(slow_task("task-B", 2.0)),
        asyncio.create_task(slow_task("task-C", 0.5)),
    ]
    done, pending = await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)

    # 最初の完了タスクの結果を使う
    first_result = next(iter(done)).result()
    print(f"最初の結果: {first_result}")

    # 残りのタスクをキャンセル
    for task in pending:
        task.cancel()

asyncio.run(run_all())
asyncio.run(run_first_only())
```

**ポイント：**
- `gather` は全タスクの完了を待つ → 全結果が必要な場合
- `wait(FIRST_COMPLETED)` は最初の完了を待つ → タイムアウト処理・フェイルオーバーに使える
- `asyncio.create_task` はすぐに実行開始（`await` は後でよい）

</details>

---

### 問題 8-7: Goのチャネルパターン（fan-out / fan-in）

**問題：** 1つの入力チャネルからデータを複数のワーカーに分配（fan-out）し、結果を1つのチャネルに集約（fan-in）するパターンを実装してください。

<details>
<summary>解答</summary>

**Go**
```go
package main

import (
    "fmt"
    "sync"
)

// Fan-out: 1つのソースから複数のワーカーに分配
func fanOut(source <-chan int, numWorkers int) []<-chan int {
    outputs := make([]<-chan int, numWorkers)
    for i := range numWorkers {
        ch := make(chan int)
        outputs[i] = ch
        go func(out chan<- int) {
            for v := range source {
                out <- v * v  // 2乗を計算
            }
            close(out)
        }(ch)
    }
    return outputs
}

// Fan-in: 複数のチャネルを1つに集約
func fanIn(inputs ...<-chan int) <-chan int {
    merged := make(chan int)
    var wg sync.WaitGroup

    for _, ch := range inputs {
        wg.Add(1)
        go func(c <-chan int) {
            defer wg.Done()
            for v := range c {
                merged <- v
            }
        }(ch)
    }

    go func() {
        wg.Wait()
        close(merged)
    }()
    return merged
}

func main() {
    source := make(chan int, 10)
    go func() {
        for i := 1; i <= 10; i++ {
            source <- i
        }
        close(source)
    }()

    workers := fanOut(source, 3)
    results := fanIn(workers...)

    for r := range results {
        fmt.Println(r)
    }
}
```

**ポイント：**
- fan-out：1ソース → 複数ワーカー（並列処理で速度向上）
- fan-in：複数ソース → 1出力（結果の集約）
- **インフラ比喩：** ロードバランサー（fan-out）とログ集約（fan-in）の組み合わせ

</details>

---

### 問題 8-8: バックグラウンドジョブ（定期実行）

**問題：** 5秒ごとに全サーバーのヘルスチェックを実行し続けるバックグラウンドジョブを実装してください。アプリ終了時に正しくジョブも停止すること。

<details>
<summary>解答</summary>

**Python**
```python
import asyncio
import signal

class HealthChecker:
    def __init__(self, servers: list[str], interval: float = 5.0):
        self.servers = servers
        self.interval = interval
        self._running = False
        self._task: asyncio.Task | None = None

    async def start(self):
        self._running = True
        self._task = asyncio.create_task(self._run())

    async def stop(self):
        self._running = False
        if self._task:
            self._task.cancel()
            try:
                await self._task
            except asyncio.CancelledError:
                pass

    async def _run(self):
        while self._running:
            results = await check_all_servers(self.servers)
            for r in results:
                if not r.is_healthy:
                    print(f"ALERT: {r.server} is DOWN")
            await asyncio.sleep(self.interval)

async def main():
    checker = HealthChecker(["web-01:8080", "web-02:8080"])
    await checker.start()

    # Ctrl+C で停止
    loop = asyncio.get_event_loop()
    loop.add_signal_handler(signal.SIGTERM, lambda: asyncio.create_task(checker.stop()))

    try:
        await asyncio.Event().wait()  # 永久に待機
    except asyncio.CancelledError:
        pass
    finally:
        await checker.stop()
```

**Go**
```go
package main

import (
    "context"
    "log/slog"
    "time"
)

func startHealthChecker(ctx context.Context, servers []string, interval time.Duration) {
    go func() {
        ticker := time.NewTicker(interval)
        defer ticker.Stop()

        for {
            select {
            case <-ticker.C:
                results := checkAllServers(servers)
                for _, r := range results {
                    if !r.IsHealthy {
                        slog.Warn("server is down",
                            "server", r.Server,
                            "error", r.Err,
                        )
                    }
                }
            case <-ctx.Done():
                slog.Info("health checker stopped")
                return
            }
        }
    }()
}

func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    servers := []string{"web-01:8080", "web-02:8080"}
    startHealthChecker(ctx, servers, 5*time.Second)

    // メインループ（SIGTERMで終了）
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)
    <-quit

    cancel() // バックグラウンドジョブを停止
    time.Sleep(100 * time.Millisecond) // 後処理の完了を待つ
}
```

**ポイント：**
- `context.WithCancel` で親からキャンセルを伝播させる
- `time.NewTicker` は指定間隔でチャネルにシグナルを送る（`time.Sleep` のループより正確）
- SIGTERM受信時にバックグラウンドジョブも適切に停止させる

</details>
