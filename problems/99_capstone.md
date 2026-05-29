# 総合演習

各カテゴリで学んだ内容を組み合わせた実践的な課題です。

---

## 総合問題 A: サーバー管理 REST API の実装

**課題：** 以下の要件を満たすバックエンドAPIを実装してください。

1. `POST /auth/login` — ユーザー認証（パスワード検証）でJWTを発行
2. `GET /servers` — 認証済みユーザーのみアクセス可能なサーバー一覧
3. `POST /servers` — サーバー登録（バリデーション付き）
4. PostgreSQLにデータを永続化
5. 全エンドポイントに構造化ログ出力
6. Dockerで起動できる

**参考ファイル構成（Python/FastAPI）**
```
app/
├── main.py          # FastAPI app + ルーター登録
├── config.py        # pydantic-settings
├── models.py        # SQLAlchemy モデル
├── schemas.py       # Pydantic リクエスト/レスポンス スキーマ
├── auth.py          # JWT発行・検証
├── routers/
│   ├── auth.py      # /auth エンドポイント
│   └── servers.py   # /servers エンドポイント
└── database.py      # DB接続・セッション管理
Dockerfile
docker-compose.yml
```

**参考ファイル構成（Go）**
```
cmd/
└── server/
    └── main.go      # エントリーポイント
internal/
├── config/          # 設定管理
├── handler/         # HTTPハンドラ
├── middleware/      # 認証・ログミドルウェア
├── model/           # DBモデル
└── repository/      # DB操作
Dockerfile
docker-compose.yml
```

---

## 総合問題 B: ヘルスチェッカーの実装

**課題：** 複数サーバーを定期ポーリングするバックグラウンドサービスを実装してください。

1. 設定ファイル（YAML）から監視対象サーバーリストを読み込む
2. 5秒ごとに全サーバーに対して並行ヘルスチェックを実施（最大10並行）
3. ステータスが変化したとき（UP→DOWN、DOWN→UP）にログ出力
4. `GET /status` でリアルタイムの全サーバー状態を返す
5. graceful shutdown 対応

**設計のヒント**
```
config.yaml
├── servers: [web-01:8080, web-02:8080, db-01:5432]
└── interval: 5s

実装コンポーネント:
├── ConfigLoader  — YAMLから設定を読む
├── Checker       — 並行ヘルスチェック（ワーカープール）
├── StatusStore   — 最新ステータスをメモリに保持（sync.RWMutex）
└── HTTPServer    — GET /status を提供
```

---

## 学習ロードマップ

```
Week 1-2  : カテゴリ 1-2（変数・型・関数・エラーハンドリング）
Week 3-4  : カテゴリ 3（REST API）
Week 5-6  : カテゴリ 4-5（DB・認証）
Week 7    : カテゴリ 6（テスト）
Week 8    : カテゴリ 7-10（Docker・非同期・ロギング・設定）
Week 9-10 : 総合演習 A または B を実装
```

> **アドバイス：**  
> インフラエンジニアの強みは「本番で何が起きるか」のイメージがあること。  
> コードを書くときも「これはCPUを使いすぎないか」「ネットワーク接続は適切に閉じているか」「ログは監視ツールで拾えるか」を常に意識すると、品質の高いバックエンドコードが書けます。
