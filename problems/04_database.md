# 4. DB 操作（SQL・ORM）

> **インフラ視点の補足**  
> MySQLやPostgreSQLのバックアップ・監視はやったことがあっても、アプリからSQLを発行する経験は少ないかもしれません。ORMはSQLを直接書かずにオブジェクト操作でDB操作できる仕組みですが、実行されるSQLを把握しないとN+1問題などのパフォーマンス問題が起きます。

---

### 問題 4-1: DB接続とテーブル作成

**問題：** PostgreSQLに接続し、`servers` テーブルを作成してください。接続プールも適切に設定してください。

<details>
<summary>解答</summary>

**Python（SQLAlchemy）**
```python
# pip install sqlalchemy psycopg2-binary
from sqlalchemy import create_engine, Column, String, Integer, Boolean
from sqlalchemy.orm import DeclarativeBase, Session

DATABASE_URL = "postgresql://user:password@localhost:5432/mydb"
engine = create_engine(
    DATABASE_URL,
    echo=True,           # 発行されるSQLをログ出力（開発時のみ）
    pool_size=10,        # 接続プールサイズ
    max_overflow=20,     # プール超過時の最大追加接続数
)

class Base(DeclarativeBase):
    pass

class Server(Base):
    __tablename__ = "servers"

    id = Column(String, primary_key=True)
    name = Column(String, nullable=False)
    ip_address = Column(String, nullable=False)
    port = Column(Integer, default=80)
    is_running = Column(Boolean, default=False)

# テーブル作成（本番ではAlembicなどのマイグレーションツールを使う）
Base.metadata.create_all(engine)
```

**Go（database/sql + lib/pq）**
```go
package main

import (
    "database/sql"
    "log"

    _ "github.com/lib/pq"
)

const dsn = "host=localhost port=5432 user=user password=password dbname=mydb sslmode=disable"

func main() {
    db, err := sql.Open("postgres", dsn)
    if err != nil {
        log.Fatal(err)
    }
    defer db.Close()

    // 接続プールの設定（本番では必須）
    db.SetMaxOpenConns(25)
    db.SetMaxIdleConns(10)

    // 接続確認
    if err := db.Ping(); err != nil {
        log.Fatalf("DB接続失敗: %v", err)
    }

    _, err = db.Exec(`
        CREATE TABLE IF NOT EXISTS servers (
            id         TEXT PRIMARY KEY,
            name       TEXT NOT NULL,
            ip_address TEXT NOT NULL,
            port       INTEGER DEFAULT 80,
            is_running BOOLEAN DEFAULT FALSE
        )
    `)
    if err != nil {
        log.Fatal(err)
    }
}
```

**ポイント：**
- 接続プールは「常時接続を再利用する仕組み」— 毎回TCP接続を張るのはコストが高い
- `echo=True` は開発中に発行されるSQLを確認するのに必須 — 本番では無効化する
- `db.Ping()` で実際に接続できるか起動時に確認する（Fail Fast）

</details>

---

### 問題 4-2: INSERT / SELECT（基本CRUD）

**問題：** サーバーの登録・取得・更新・削除をDBで実装してください。

<details>
<summary>解答</summary>

**Python（SQLAlchemy ORM）**
```python
import uuid
from sqlalchemy.orm import Session

def create_server(session: Session, name: str, ip_address: str, port: int = 80) -> Server:
    server = Server(
        id=str(uuid.uuid4()),
        name=name,
        ip_address=ip_address,
        port=port,
    )
    session.add(server)
    session.commit()
    session.refresh(server)
    return server

def get_server(session: Session, server_id: str) -> Server | None:
    return session.get(Server, server_id)

def list_servers(session: Session) -> list[Server]:
    return session.query(Server).all()

def update_server(session: Session, server_id: str, port: int) -> Server | None:
    server = session.get(Server, server_id)
    if server is None:
        return None
    server.port = port
    session.commit()
    return server

def delete_server(session: Session, server_id: str) -> bool:
    server = session.get(Server, server_id)
    if server is None:
        return False
    session.delete(server)
    session.commit()
    return True

with Session(engine) as session:
    s = create_server(session, "web-01", "10.0.0.1")
    print(list_servers(session))
```

**Go（database/sql）**
```go
package main

import (
    "database/sql"
    "fmt"
)

type Server struct {
    ID        string
    Name      string
    IPAddress string
    Port      int
    IsRunning bool
}

func createServer(db *sql.DB, s Server) error {
    _, err := db.Exec(
        `INSERT INTO servers (id, name, ip_address, port) VALUES ($1, $2, $3, $4)`,
        s.ID, s.Name, s.IPAddress, s.Port,
    )
    return err
}

func getServer(db *sql.DB, id string) (*Server, error) {
    row := db.QueryRow(
        `SELECT id, name, ip_address, port, is_running FROM servers WHERE id = $1`, id,
    )
    var s Server
    err := row.Scan(&s.ID, &s.Name, &s.IPAddress, &s.Port, &s.IsRunning)
    if err == sql.ErrNoRows {
        return nil, nil
    }
    return &s, err
}

func listServers(db *sql.DB) ([]Server, error) {
    rows, err := db.Query(`SELECT id, name, ip_address, port, is_running FROM servers`)
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var servers []Server
    for rows.Next() {
        var s Server
        if err := rows.Scan(&s.ID, &s.Name, &s.IPAddress, &s.Port, &s.IsRunning); err != nil {
            return nil, err
        }
        servers = append(servers, s)
    }
    return servers, rows.Err()
}

func deleteServer(db *sql.DB, id string) error {
    res, err := db.Exec(`DELETE FROM servers WHERE id = $1`, id)
    if err != nil {
        return err
    }
    n, _ := res.RowsAffected()
    if n == 0 {
        return fmt.Errorf("server %s not found", id)
    }
    return nil
}
```

**ポイント：**
- `$1, $2` (PostgreSQL) / `?` (MySQL) はプレースホルダー — SQLインジェクション対策の基本
- `rows.Close()` の `defer` 忘れはコネクションリークを起こす（`ulimit -n` の問題と同じ感覚）
- `rows.Err()` は `rows.Next()` 中に起きたエラーを取得する — 忘れがちなので注意

</details>

---

### 問題 4-3: WHERE句・検索・ソート

**問題：** 以下の検索機能を実装してください。
- ポートが指定値と一致するサーバーを取得
- 名前で部分一致検索（LIKE）
- ポート番号の昇順でソート

<details>
<summary>解答</summary>

**Python（SQLAlchemy）**
```python
from sqlalchemy.orm import Session
from sqlalchemy import select, or_

def find_by_port(session: Session, port: int) -> list[Server]:
    return session.query(Server).filter(Server.port == port).all()

def search_by_name(session: Session, keyword: str) -> list[Server]:
    return session.query(Server).filter(
        Server.name.ilike(f"%{keyword}%")  # ilike = 大文字小文字無視
    ).all()

def list_sorted(session: Session) -> list[Server]:
    return session.query(Server).order_by(Server.port.asc()).all()

# SQLAlchemy 2.x スタイル（推奨）
def find_by_port_v2(session: Session, port: int) -> list[Server]:
    stmt = select(Server).where(Server.port == port).order_by(Server.name)
    return session.scalars(stmt).all()
```

**Go**
```go
package main

import (
    "database/sql"
    "fmt"
)

func findByPort(db *sql.DB, port int) ([]Server, error) {
    rows, err := db.Query(
        `SELECT id, name, ip_address, port, is_running
         FROM servers WHERE port = $1 ORDER BY name`,
        port,
    )
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    return scanServers(rows)
}

func searchByName(db *sql.DB, keyword string) ([]Server, error) {
    rows, err := db.Query(
        `SELECT id, name, ip_address, port, is_running
         FROM servers WHERE name ILIKE $1`,
        "%"+keyword+"%",
    )
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    return scanServers(rows)
}

func listSorted(db *sql.DB) ([]Server, error) {
    rows, err := db.Query(
        `SELECT id, name, ip_address, port, is_running
         FROM servers ORDER BY port ASC`,
    )
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    return scanServers(rows)
}

func scanServers(rows *sql.Rows) ([]Server, error) {
    var servers []Server
    for rows.Next() {
        var s Server
        if err := rows.Scan(&s.ID, &s.Name, &s.IPAddress, &s.Port, &s.IsRunning); err != nil {
            return nil, err
        }
        servers = append(servers, s)
    }
    return servers, rows.Err()
}

_ = fmt.Sprintf
```

**ポイント：**
- `ILIKE` は PostgreSQL の大文字小文字無視のLIKE（MySQLは `LIKE` が標準で無視する）
- プレースホルダーに `%keyword%` をそのまま渡せる — 文字列連結でSQLを組み立てない
- ヘルパー関数（`scanServers`）でスキャン処理を共通化すると重複を減らせる

</details>

---

### 問題 4-4: トランザクション

**問題：** サーバーAを削除してサーバーBを登録する処理を、アトミックに（どちらかが失敗したら両方ロールバック）実装してください。

<details>
<summary>解答</summary>

**Python（SQLAlchemy）**
```python
from sqlalchemy.orm import Session

def replace_server(session: Session, old_id: str, new_server: Server) -> None:
    try:
        old = session.get(Server, old_id)
        if old is None:
            raise ValueError(f"Server {old_id} not found")
        session.delete(old)
        session.add(new_server)
        session.commit()
    except Exception:
        session.rollback()
        raise
```

**Go**
```go
func replaceServer(db *sql.DB, oldID string, newServer Server) error {
    tx, err := db.Begin()
    if err != nil {
        return err
    }
    defer tx.Rollback() // Commit後は無効になるので常に書いてOK

    res, err := tx.Exec(`DELETE FROM servers WHERE id = $1`, oldID)
    if err != nil {
        return err
    }
    if n, _ := res.RowsAffected(); n == 0 {
        return fmt.Errorf("server %s not found", oldID)
    }

    _, err = tx.Exec(
        `INSERT INTO servers (id, name, ip_address, port) VALUES ($1, $2, $3, $4)`,
        newServer.ID, newServer.Name, newServer.IPAddress, newServer.Port,
    )
    if err != nil {
        return err
    }

    return tx.Commit()
}
```

**ポイント：**
- `defer tx.Rollback()` パターンはGoの定番 — Commitが成功した後のRollbackは無効（no-op）
- トランザクションはDBの「ACID」のA（原子性）とI（分離性）を保証する
- **インフラ比喩：** `iptables -t nat` のルール変更に `--check` してから適用するようなもの

</details>

---

### 問題 4-5: マイグレーション（Alembic）

**問題：** `servers` テーブルに `created_at` カラムを追加するAlembicマイグレーションを作成してください。

<details>
<summary>解答</summary>

**Python（Alembic）**
```bash
# セットアップ
pip install alembic
alembic init migrations

# マイグレーション生成
alembic revision --autogenerate -m "add_created_at_to_servers"
```

```python
# migrations/versions/xxxx_add_created_at_to_servers.py
from alembic import op
import sqlalchemy as sa
from datetime import datetime, timezone

def upgrade() -> None:
    op.add_column(
        "servers",
        sa.Column(
            "created_at",
            sa.DateTime(timezone=True),
            nullable=False,
            server_default=sa.text("NOW()"),
        ),
    )

def downgrade() -> None:
    op.drop_column("servers", "created_at")
```

```bash
# 適用
alembic upgrade head

# ロールバック
alembic downgrade -1
```

**Go（手書きマイグレーション）**
```go
// 本番では golang-migrate などのツールを使う
// go get -u github.com/golang-migrate/migrate/v4

// migrations/000002_add_created_at.up.sql
// ALTER TABLE servers ADD COLUMN created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW();

// migrations/000002_add_created_at.down.sql
// ALTER TABLE servers DROP COLUMN created_at;
```

```go
package main

import (
    "database/sql"
    "log"

    "github.com/golang-migrate/migrate/v4"
    "github.com/golang-migrate/migrate/v4/database/postgres"
    _ "github.com/golang-migrate/migrate/v4/source/file"
)

func runMigrations(db *sql.DB) {
    driver, err := postgres.WithInstance(db, &postgres.Config{})
    if err != nil {
        log.Fatal(err)
    }
    m, err := migrate.NewWithDatabaseInstance(
        "file://migrations", "postgres", driver,
    )
    if err != nil {
        log.Fatal(err)
    }
    if err := m.Up(); err != nil && err != migrate.ErrNoChange {
        log.Fatal(err)
    }
}
```

**ポイント：**
- `upgrade` で前進、`downgrade` で巻き戻し — スキーマ変更を安全に管理する
- `--autogenerate` はモデルとDBのdiffを自動検出する（ただし手動確認は必須）
- **インフラ比喩：** `ansible-playbook` のべき等性のある変更管理と同じ発想

</details>

---

### 問題 4-6: N+1問題とJOIN

**問題：** `servers` テーブルと `tags` テーブルが多対多で関連しています。サーバー一覧取得時にタグも一緒に取得する際にN+1問題が起きないようにしてください。

<details>
<summary>解答</summary>

**Python（SQLAlchemy）**
```python
from sqlalchemy import Column, String, ForeignKey, Table
from sqlalchemy.orm import relationship, joinedload

# 中間テーブル
server_tags = Table(
    "server_tags",
    Base.metadata,
    Column("server_id", String, ForeignKey("servers.id")),
    Column("tag_id", String, ForeignKey("tags.id")),
)

class Tag(Base):
    __tablename__ = "tags"
    id = Column(String, primary_key=True)
    name = Column(String, nullable=False)

class Server(Base):
    __tablename__ = "servers"
    id = Column(String, primary_key=True)
    name = Column(String, nullable=False)
    tags = relationship("Tag", secondary=server_tags, lazy="select")

# NG: N+1が発生（サーバー数分だけSELECT TAGSが走る）
def list_servers_bad(session: Session):
    servers = session.query(Server).all()
    for s in servers:
        print(s.tags)  # ここでN回クエリが走る！

# OK: joinedload で1クエリにまとめる
def list_servers_good(session: Session):
    servers = session.query(Server).options(joinedload(Server.tags)).all()
    for s in servers:
        print(s.tags)  # 追加クエリなし
```

**Go（SQLで手書きJOIN）**
```go
// JOIN で一度に取得
const query = `
    SELECT s.id, s.name, t.name as tag_name
    FROM servers s
    LEFT JOIN server_tags st ON s.id = st.server_id
    LEFT JOIN tags t ON st.tag_id = t.id
    ORDER BY s.name
`

func listServersWithTags(db *sql.DB) (map[string][]string, error) {
    rows, err := db.Query(query)
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    // server_id -> tags のマップに集約
    result := map[string][]string{}
    for rows.Next() {
        var serverID, serverName string
        var tagName *string // タグなしの場合は NULL
        if err := rows.Scan(&serverID, &serverName, &tagName); err != nil {
            return nil, err
        }
        if tagName != nil {
            result[serverID] = append(result[serverID], *tagName)
        } else {
            result[serverID] = []string{} // タグなし
        }
    }
    return result, rows.Err()
}
```

**ポイント：**
- N+1問題：一覧取得でN件返り、各件で追加クエリが走る → 合計N+1クエリ
- Pythonの `lazy="select"` がN+1の原因 — `joinedload` / `selectinload` で解消
- `echo=True` でSQL発行数を確認するのが第一歩
- **インフラ比喩：** ループの中でSSH接続するシェルスクリプトと同じくらい遅くなる

</details>

---

### 問題 4-7: インデックスとパフォーマンス

**問題：** `servers` テーブルで頻繁に `name` と `port` で検索することがわかりました。適切なインデックスを追加し、その効果を確認してください。

<details>
<summary>解答</summary>

**SQL（共通）**
```sql
-- インデックス追加
CREATE INDEX idx_servers_name ON servers(name);
CREATE INDEX idx_servers_port ON servers(port);

-- 複合インデックス（name AND port で検索する場合）
CREATE INDEX idx_servers_name_port ON servers(name, port);

-- 実行計画の確認
EXPLAIN ANALYZE SELECT * FROM servers WHERE name = 'web-01';
-- Seq Scan（インデックスなし）→ Index Scan（インデックスあり）に変わることを確認
```

**Python（SQLAlchemy モデルに追加）**
```python
from sqlalchemy import Column, String, Integer, Index

class Server(Base):
    __tablename__ = "servers"

    id = Column(String, primary_key=True)
    name = Column(String, nullable=False, index=True)  # 単純インデックス
    port = Column(Integer, default=80)

    __table_args__ = (
        Index("idx_servers_name_port", "name", "port"),  # 複合インデックス
    )
```

**Go（マイグレーションSQLに追記）**
```sql
-- migrations/000003_add_indexes.up.sql
CREATE INDEX CONCURRENTLY idx_servers_name ON servers(name);
CREATE INDEX CONCURRENTLY idx_servers_port ON servers(port);

-- migrations/000003_add_indexes.down.sql
DROP INDEX IF EXISTS idx_servers_name;
DROP INDEX IF EXISTS idx_servers_port;
```

**EXPLAIN の読み方**
```
-- インデックスあり（高速）
Index Scan using idx_servers_name on servers  (cost=0.28..8.29 rows=1)
  Index Cond: (name = 'web-01'::text)

-- インデックスなし（低速）
Seq Scan on servers  (cost=0.00..21.00 rows=1000)
  Filter: (name = 'web-01'::text)
```

**ポイント：**
- `CONCURRENTLY` をつけると本番稼働中でもロックなしでインデックスを作成できる
- 全件検索（`SELECT *` without WHERE）にはインデックスが使われない
- インデックスは書き込み（INSERT/UPDATE）を遅くするトレードオフがある
- **インフラ比喩：** DNSキャッシュと同じ — 最初の解決は重いが2回目以降は速い

</details>

---

### 問題 4-8: 集計クエリ（COUNT / GROUP BY）

**問題：** 以下の集計クエリを実装してください。
- ポートごとのサーバー数
- 稼働中のサーバー数と停止中のサーバー数

<details>
<summary>解答</summary>

**Python（SQLAlchemy）**
```python
from sqlalchemy import func, select
from sqlalchemy.orm import Session

def count_by_port(session: Session) -> list[tuple[int, int]]:
    result = session.execute(
        select(Server.port, func.count(Server.id).label("count"))
        .group_by(Server.port)
        .order_by(Server.port)
    )
    return result.all()  # [(80, 5), (443, 3), (5432, 1)]

def count_by_status(session: Session) -> dict[str, int]:
    result = session.execute(
        select(Server.is_running, func.count(Server.id).label("count"))
        .group_by(Server.is_running)
    )
    return {
        "running": 0,
        "stopped": 0,
        **{("running" if r else "stopped"): c for r, c in result}
    }
```

**Go**
```go
type PortCount struct {
    Port  int `json:"port"`
    Count int `json:"count"`
}

func countByPort(db *sql.DB) ([]PortCount, error) {
    rows, err := db.Query(`
        SELECT port, COUNT(*) as count
        FROM servers
        GROUP BY port
        ORDER BY port
    `)
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var result []PortCount
    for rows.Next() {
        var pc PortCount
        if err := rows.Scan(&pc.Port, &pc.Count); err != nil {
            return nil, err
        }
        result = append(result, pc)
    }
    return result, rows.Err()
}

type StatusCount struct {
    Running int `json:"running"`
    Stopped int `json:"stopped"`
}

func countByStatus(db *sql.DB) (StatusCount, error) {
    row := db.QueryRow(`
        SELECT
            COUNT(*) FILTER (WHERE is_running = true)  AS running,
            COUNT(*) FILTER (WHERE is_running = false) AS stopped
        FROM servers
    `)
    var sc StatusCount
    return sc, row.Scan(&sc.Running, &sc.Stopped)
}
```

**ポイント：**
- `FILTER (WHERE ...)` は PostgreSQL の条件付きカウント — 1クエリで複数の集計ができる
- SQLAlchemy の `func.count()` は `COUNT()` に変換される
- 集計クエリはアプリ側でループするより DB に任せる方が圧倒的に速い

</details>

---

### 問題 4-9: DBマイグレーションの実践（UP/DOWN）

**問題：** 以下の変更を安全にロールバック可能なマイグレーションとして実装してください。
1. `servers` テーブルに `environment` カラム（`'prod'` / `'staging'` / `'dev'`）を追加
2. デフォルト値は `'dev'`
3. 既存レコードを `'prod'` に一括更新

<details>
<summary>解答</summary>

**Python（Alembic）**
```python
# migrations/versions/xxxx_add_environment.py
from alembic import op
import sqlalchemy as sa

def upgrade() -> None:
    # カラム追加（まずNULL許容で追加してからデフォルト設定）
    op.add_column("servers", sa.Column("environment", sa.String, nullable=True))

    # 既存レコードを更新
    op.execute("UPDATE servers SET environment = 'prod'")

    # NOT NULL制約を追加
    op.alter_column("servers", "environment", nullable=False, server_default="dev")

def downgrade() -> None:
    op.drop_column("servers", "environment")
```

**Go（golang-migrate + SQL）**
```sql
-- migrations/000004_add_environment.up.sql
ALTER TABLE servers ADD COLUMN environment VARCHAR NOT NULL DEFAULT 'dev';
UPDATE servers SET environment = 'prod';

-- migrations/000004_add_environment.down.sql
ALTER TABLE servers DROP COLUMN environment;
```

**ポイント：**
- `NOT NULL` カラムを追加するとき「先にNULL許容で追加 → データ埋め → NOT NULL化」の3ステップが安全
- 大量データへの `UPDATE` はロックに注意 — バッチ処理や `LIMIT` で分割することも検討する
- `downgrade` は常に `upgrade` の逆操作になるよう実装する

</details>
