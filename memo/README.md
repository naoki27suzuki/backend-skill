## ディレクトリ構造

```
server/
├── src/                        # アプリケーション本体
│   ├── config/                 # アプリ全体の設定
│   ├── middlewares/            # ミドルウェア
│   ├── models/                 # データモデル定義
│   ├── db/                     # PostgreSQL接続・シーダー
│   ├── migration/              # DBマイグレーション（Alembic）
│   ├── dynamodb/               # DynamoDB接続・マイグレーション・シーダー
│   ├── logics/                 # ビジネスロジック本体
│   └── utils/                  # 汎用ユーティリティ
├── tests/                      # テストコード
├── data/                       # ローカル開発用データ（DynamoDB等）
├── docker_compose_database/    # DB用 Docker Compose設定
└── .docker/                    # 環境別 Dockerfileなど
```

### `src/config/` — アプリ全体の設定

FastAPIアプリの初期化に必要な設定をまとめるディレクトリ。

| ファイル | 内容 |
|---|---|
| `base.py` | FastAPIアプリのセットアップ（ミドルウェア・ルーター・例外ハンドラの登録） |
| `env.py` | 環境変数の読み込みと管理 |
| `constants.py` | アプリ全体で使う定数 |
| `message_constants.py` | APIレスポンスで使うメッセージ文字列の定数 |
| `routes.py` | 各ルーターをアプリに登録する設定ファイル |
| `routers.py` | ルーターの共通設定 |
| `middlewares.py` | ミドルウェアの登録設定 |
| `logger/` | ロガーの設定とコンテキスト管理 |

---

### `src/middlewares/` — ミドルウェア

リクエスト処理の前後に共通で実行される処理を置くディレクトリ。認証・ロギング・CORS対応などが含まれる。

---

### `src/models/` — データモデル定義

アプリ全体で使うデータ構造を定義するディレクトリ。

| サブディレクトリ | 内容 |
|---|---|
| `table/` | SQLAlchemyのORMモデル（テーブル定義）。`master/`には各種マスタテーブルのモデルが入る |
| `api/request/` | APIリクエストのバリデーション用Pydanticモデル |
| `api/response/` | APIレスポンスのスキーマ定義用Pydanticモデル |

> `table/`配下にモデルを追加したら`models/__init__.py`へのimportを忘れずに（マイグレーション検出に必要）。

---

### `src/db/` — PostgreSQL接続・シーダー

PostgreSQL（SQLAlchemy）に関連するコードを置くディレクトリ。

| ファイル/ディレクトリ | 内容 |
|---|---|
| `database.py` | DBセッションの生成・管理 |
| `seeders/` | ローカル開発用の初期データ投入スクリプト群 |
| `seeders/prod/` | 本番環境向けの初期データ投入スクリプト |

---

### `src/migration/` — DBマイグレーション

Alembicを使ったスキーママイグレーション管理ディレクトリ。

| ディレクトリ | 内容 |
|---|---|
| `alembic_specific/` | Alembicの設定ファイルとマイグレーションスクリプト |

---

### `src/dynamodb/` — DynamoDB関連

DynamoDB（AWS）へのアクセスに関するコードをまとめたディレクトリ。PostgreSQLとは独立した構成になっている。

| サブディレクトリ/ファイル | 内容 |
|---|---|
| `crud_base.py` | DynamoDBのCRUD操作をラップした基底クラス |
| `models/` | DynamoDB用のPydanticモデル定義 |
| `migrations/` | DynamoDBテーブルの作成・変更を管理するマイグレーションスクリプト |
| `migration/` | マイグレーション実行エンジン（`runner.py`・`base.py`） |
| `seeders/` | DynamoDB用の初期データ投入スクリプト（`local/`にローカル向けが入る） |
| `cli.py` | マイグレーション・シーダーをコマンドラインから実行するCLI |

詳細は [`src/dynamodb/README`](src/dynamodb/README) を参照。

---

### `src/logics/` — ビジネスロジック本体

APIの処理フローを担うコアディレクトリ。リクエストが届いてからレスポンスを返すまでの流れが、以下のサブディレクトリの連携で実現される。

```
リクエスト
  └─ routes/（エンドポイント定義）
       └─ dependencies/（認証・共通バリデーション）
            └─ services/（ビジネスロジック）
                 └─ repositories/（DB・外部APIアクセス）
```

#### `logics/routes/` — エンドポイント定義

FastAPIのルーターとエンドポイントを定義する。URLパスとHTTPメソッドをここで宣言し、受け取ったリクエストをserviceに渡す薄い層。

| サブディレクトリ | 対象ユーザー |
|---|---|
| `routes/` 直下 | 一般ユーザー向けAPI |
| `routes/admin/` | 管理者向けAPI |
| `routes/system_admin/` | システム管理者向けAPI |

#### `logics/dependencies/` — 依存性注入（認証・共通処理）

FastAPIのDependency Injectionを活用し、エンドポイント共通の前処理を定義する。主にJWT認証・権限チェック・リクエストオブジェクトの組み立てが含まれる。

#### `logics/services/` — ビジネスロジック

各機能のビジネスロジックを担う中心的な層。routesから呼ばれ、repositoriesを組み合わせて処理を行う。

| サブディレクトリ | 対象 |
|---|---|
| `services/` 直下 | 一般機能（チャット・ファイル解析・プロンプト管理など） |
| `services/common/` | 複数サービスで共有するロジック |
| `services/admin/` | 管理者機能のビジネスロジック |
| `services/system_admin/` | システム管理機能のビジネスロジック |
| `services/batch/` | バッチ処理のロジック |

#### `logics/repositories/` — データアクセス層

DBや外部サービス（S3・Google Drive・Elasticsearchなど）との通信を担う。serviceから呼ばれ、データの取得・保存・更新・削除を実行する。

| サブディレクトリ | 対象 |
|---|---|
| `repositories/` 直下 | 一般テーブル・外部サービスへのアクセス |
| `repositories/admin/` | 管理者機能向けのデータアクセス |
| `repositories/batch/` | バッチ処理向けのデータアクセス |
| `repositories/system_admin/` | システム管理機能向けのデータアクセス |

詳細は [`src/logics/repositories/README.md`](src/logics/repositories/README.md) を参照。

#### `logics/auth/` — 認証処理

JWTトークンの検証・ユーザー情報の抽出・認証コンテキスト管理を担う。

#### `logics/tools/` — LLM連携ツール

Claude・GPT・Gemini・Azureなど各LLMとの通信処理をカプセル化したモジュール群。serviceからはこのtoolsを呼ぶことでLLMの差異を吸収する。

#### `logics/interface/` — 型定義・インターフェース

サービス間でやり取りするデータ構造の型定義やプロトコル（インターフェース）を置く。各機能の入出力の契約を明示する。

#### `logics/usecases/` — 複合ユースケース

複数のserviceをまたぐ複雑な処理フロー（例: OAuth認証フロー全体）をまとめるディレクトリ。

#### `logics/exceptions/` — 例外定義

アプリ固有の例外クラスを定義する。カテゴリ別（`not_found/`, `conflict/`, `validation/`, `auth/`, `database/`, `external/`）に整理されている。

#### `logics/batch/` — バッチ処理エントリポイント

定期実行や非同期で動くバッチ処理のエントリポイントを置くディレクトリ。

---

### `src/utils/` — 汎用ユーティリティ

特定の機能に依存しない汎用的なヘルパー関数・クラスを置くディレクトリ。ファイル変換・暗号化・日時処理・CSV出力・WebSocketマネージャーなど多岐にわたる。

---

### `tests/` — テストコード

pytestを使ったテストコード。`services/`, `repositories/`, `router/`, `tools/`のサブディレクトリに分かれており、対応する`src/`の構造を反映している。

---

### `data/` — ローカル開発用データ

ローカル開発環境でのみ使う永続化データを置くディレクトリ（例: DynamoDB Localのデータファイル）。

---

### `.docker/` — 環境別Docker設定

`dev/`, `stage/`, `prod/`の3環境それぞれに対応したDockerfileやNginx設定を格納。

---

### `docker_compose_database/` — DB用Docker Compose

PostgreSQLなどのデータベースをローカルで立ち上げるためのDocker Compose設定ファイル。
