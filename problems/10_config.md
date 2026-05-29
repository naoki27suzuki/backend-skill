# 10. 設定管理・環境変数

> **インフラ視点の補足**  
> Ansibleの `vars_files` やKubernetesの `ConfigMap/Secret` と同じ課題をアプリレベルで解決します。「環境ごとに設定を切り替え、シークレットはコードに含めない」が原則です。12 Factor App の設定原則（環境変数で管理）がバックエンド開発のスタンダードです。

---

### 問題 10-1: 環境変数からの設定読み込み（基本）

**問題：** アプリ起動時に環境変数から設定を読み込み、必須項目が未設定の場合はエラーで終了する仕組みを実装してください。

<details>
<summary>解答</summary>

**Python（pydantic-settings）**
```python
# pip install pydantic-settings
from pydantic_settings import BaseSettings
from pydantic import Field

class Settings(BaseSettings):
    database_url: str           # 必須（デフォルトなし）
    secret_key: str             # 必須
    port: int = Field(default=8080)
    debug: bool = Field(default=False)
    log_level: str = Field(default="INFO")

    class Config:
        env_file = ".env"       # .envファイルも読み込む

settings = Settings()  # 必須項目未設定はここで ValidationError

print(settings.port)
print(settings.database_url)
```

**Go**
```go
package config

import (
    "fmt"
    "os"
    "strconv"
)

type Config struct {
    DatabaseURL string
    SecretKey   string
    Port        int
    Debug       bool
}

func Load() (*Config, error) {
    cfg := &Config{}

    if cfg.DatabaseURL = os.Getenv("DATABASE_URL"); cfg.DatabaseURL == "" {
        return nil, fmt.Errorf("DATABASE_URL is required")
    }
    if cfg.SecretKey = os.Getenv("SECRET_KEY"); cfg.SecretKey == "" {
        return nil, fmt.Errorf("SECRET_KEY is required")
    }

    cfg.Port = 8080
    if p := os.Getenv("PORT"); p != "" {
        port, err := strconv.Atoi(p)
        if err != nil {
            return nil, fmt.Errorf("PORT must be a number: %w", err)
        }
        cfg.Port = port
    }
    cfg.Debug = os.Getenv("DEBUG") == "true"
    return cfg, nil
}
```

**ポイント：**
- シークレット（DB接続文字列、JWTキー）は環境変数で渡す — コードにハードコードしない
- Go では起動時に `config.Load()` を呼び、エラーなら即終了（Fail Fast）が推奨
- **インフラ比喩：** K8s の `ConfigMap` + `Secret` の値を `envFrom` でPodに渡す構成と同じ考え方

</details>

---

### 問題 10-2: .env ファイルの管理

**問題：** 開発環境用の `.env` ファイルを作成し、`.env.example`（サンプル）と `.gitignore` も整備してください。

<details>
<summary>解答</summary>

```bash
# .env（gitignore で管理 — 実際の値を含む）
DATABASE_URL=postgresql://dev:devpass@localhost:5432/devdb
SECRET_KEY=local-development-secret-key-not-for-production
PORT=8080
DEBUG=true
LOG_LEVEL=DEBUG
REDIS_URL=redis://localhost:6379
```

```bash
# .env.example（gitに含める — サンプル値のみ）
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
SECRET_KEY=your-secret-key-min-32-chars
PORT=8080
DEBUG=false
LOG_LEVEL=INFO
REDIS_URL=redis://localhost:6379
```

```gitignore
# .gitignore
.env
.env.local
.env.*.local
# .env.example は含める（.gitignoreに書かない）
```

**Python での読み込み**
```python
from dotenv import load_dotenv
import os

# 開発環境のみ .env を読み込む（本番は環境変数が直接設定される）
load_dotenv()

db_url = os.getenv("DATABASE_URL")
```

**Go での読み込み**
```go
// go get github.com/joho/godotenv
package main

import (
    "log"
    "os"

    "github.com/joho/godotenv"
)

func main() {
    // 開発環境のみ .env を読み込む
    if os.Getenv("APP_ENV") != "production" {
        if err := godotenv.Load(); err != nil {
            log.Println(".envファイルが見つかりません（本番環境では正常）")
        }
    }
    // ...
}
```

**ポイント：**
- `.env` は**絶対にコミットしない** — パスワードや秘密鍵が流出する
- `.env.example` はドキュメントとしてコミットする — 新しいメンバーの環境構築に必要
- 本番では `.env` ファイルを使わず、K8s Secret や AWS Secrets Manager などから取得する

</details>

---

### 問題 10-3: 環境ごとの設定分岐

**問題：** `development` / `staging` / `production` の3環境で異なる設定を切り替える仕組みを実装してください。

<details>
<summary>解答</summary>

**Python**
```python
import os
from pydantic_settings import BaseSettings
from pydantic import Field

class BaseConfig(BaseSettings):
    app_env: str = "development"
    port: int = 8080
    log_level: str = "INFO"
    database_url: str
    secret_key: str

class DevelopmentConfig(BaseConfig):
    debug: bool = True
    log_level: str = "DEBUG"
    database_pool_size: int = 5

class StagingConfig(BaseConfig):
    debug: bool = False
    database_pool_size: int = 10

class ProductionConfig(BaseConfig):
    debug: bool = False
    log_level: str = "WARNING"
    database_pool_size: int = 25

def get_config() -> BaseConfig:
    env = os.getenv("APP_ENV", "development")
    configs = {
        "development": DevelopmentConfig,
        "staging": StagingConfig,
        "production": ProductionConfig,
    }
    cls = configs.get(env)
    if cls is None:
        raise ValueError(f"Unknown APP_ENV: {env}")
    return cls()

config = get_config()
```

**Go**
```go
package config

import (
    "fmt"
    "os"
)

type Config struct {
    AppEnv          string
    Port            int
    LogLevel        string
    Debug           bool
    DatabaseURL     string
    DatabasePoolSize int
    SecretKey       string
}

func Load() (*Config, error) {
    base, err := loadBase()
    if err != nil {
        return nil, err
    }

    switch base.AppEnv {
    case "development":
        base.Debug = true
        base.LogLevel = "DEBUG"
        base.DatabasePoolSize = 5
    case "staging":
        base.Debug = false
        base.DatabasePoolSize = 10
    case "production":
        base.Debug = false
        base.LogLevel = "WARN"
        base.DatabasePoolSize = 25
    default:
        return nil, fmt.Errorf("unknown APP_ENV: %s", base.AppEnv)
    }
    return base, nil
}

func loadBase() (*Config, error) {
    cfg := &Config{
        AppEnv:   getEnvOrDefault("APP_ENV", "development"),
        Port:     8080,
        LogLevel: "INFO",
    }
    if cfg.DatabaseURL = os.Getenv("DATABASE_URL"); cfg.DatabaseURL == "" {
        return nil, fmt.Errorf("DATABASE_URL is required")
    }
    if cfg.SecretKey = os.Getenv("SECRET_KEY"); cfg.SecretKey == "" {
        return nil, fmt.Errorf("SECRET_KEY is required")
    }
    return cfg, nil
}

func getEnvOrDefault(key, defaultVal string) string {
    if v := os.Getenv(key); v != "" {
        return v
    }
    return defaultVal
}
```

**ポイント：**
- `APP_ENV` を唯一の環境変数として、残りの設定はコードで分岐させる
- データベースの接続プールサイズなどの性能パラメータは環境によって大きく異なる
- **インフラ比喩：** Ansible の `host_vars` / `group_vars` で環境ごとに変数を分けるのと同じ

</details>

---

### 問題 10-4: YAMLファイルからの設定読み込み

**問題：** アプリ設定をYAMLファイルから読み込んでください。環境変数でYAMLの値を上書きできるようにしてください。

<details>
<summary>解答</summary>

**Python（PyYAML）**
```python
# pip install pyyaml
import yaml
import os
from dataclasses import dataclass

@dataclass
class ServerConfig:
    host: str
    port: int

@dataclass
class AppConfig:
    server: ServerConfig
    database_url: str
    log_level: str

def load_config(filepath: str = "config.yaml") -> AppConfig:
    with open(filepath) as f:
        data = yaml.safe_load(f)

    # 環境変数で上書き（12 Factor App の原則）
    if db_url := os.getenv("DATABASE_URL"):
        data["database_url"] = db_url
    if log_level := os.getenv("LOG_LEVEL"):
        data["log_level"] = log_level

    return AppConfig(
        server=ServerConfig(**data["server"]),
        database_url=data["database_url"],
        log_level=data.get("log_level", "INFO"),
    )
```

```yaml
# config.yaml
server:
  host: "0.0.0.0"
  port: 8080

database_url: "postgresql://dev:devpass@localhost:5432/devdb"
log_level: "INFO"
```

**Go（gopkg.in/yaml.v3）**
```go
// go get gopkg.in/yaml.v3
package config

import (
    "os"
    "gopkg.in/yaml.v3"
)

type AppConfig struct {
    Server struct {
        Host string `yaml:"host"`
        Port int    `yaml:"port"`
    } `yaml:"server"`
    DatabaseURL string `yaml:"database_url"`
    LogLevel    string `yaml:"log_level"`
}

func LoadFromYAML(filepath string) (*AppConfig, error) {
    data, err := os.ReadFile(filepath)
    if err != nil {
        return nil, err
    }

    var cfg AppConfig
    if err := yaml.Unmarshal(data, &cfg); err != nil {
        return nil, err
    }

    // 環境変数で上書き
    if v := os.Getenv("DATABASE_URL"); v != "" {
        cfg.DatabaseURL = v
    }
    if v := os.Getenv("LOG_LEVEL"); v != "" {
        cfg.LogLevel = v
    }
    return &cfg, nil
}
```

**ポイント：**
- YAMLはデフォルト値・コメント付きで設定を管理しやすい
- 秘密情報（パスワード等）はYAMLに書かず、環境変数で上書きする
- **インフラ比喩：** Kubernetes の `values.yaml` をHelmで上書きするのと同じパターン

</details>

---

### 問題 10-5: 設定の検証

**問題：** 設定値の整合性チェックを実装してください。例えば「本番環境では `debug=true` を禁止」「`port` は1024以上」などのルールを実装してください。

<details>
<summary>解答</summary>

**Python（Pydantic バリデーター）**
```python
from pydantic import BaseModel, Field, model_validator
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    app_env: str = "development"
    debug: bool = False
    port: int = Field(ge=1024, le=65535)
    database_url: str
    database_pool_size: int = Field(ge=1, le=100)

    @model_validator(mode="after")
    def validate_production_settings(self) -> "Settings":
        if self.app_env == "production":
            if self.debug:
                raise ValueError("本番環境では debug=true は禁止です")
            if self.database_pool_size < 10:
                raise ValueError("本番環境のDBプールサイズは10以上必要です")
        return self
```

**Go**
```go
package config

import (
    "errors"
    "fmt"
)

func (c *Config) Validate() error {
    var errs []error

    if c.Port < 1024 || c.Port > 65535 {
        errs = append(errs, fmt.Errorf("port must be between 1024 and 65535"))
    }
    if c.DatabasePoolSize < 1 || c.DatabasePoolSize > 100 {
        errs = append(errs, fmt.Errorf("database_pool_size must be between 1 and 100"))
    }
    if c.AppEnv == "production" {
        if c.Debug {
            errs = append(errs, fmt.Errorf("debug must be false in production"))
        }
        if c.DatabasePoolSize < 10 {
            errs = append(errs, fmt.Errorf("database_pool_size must be >= 10 in production"))
        }
        if len(c.SecretKey) < 32 {
            errs = append(errs, fmt.Errorf("secret_key must be at least 32 chars in production"))
        }
    }

    return errors.Join(errs...) // Go 1.20+ で複数エラーを連結
}

func Load() (*Config, error) {
    cfg, err := loadBase()
    if err != nil {
        return nil, err
    }
    if err := cfg.Validate(); err != nil {
        return nil, fmt.Errorf("invalid configuration: %w", err)
    }
    return cfg, nil
}
```

**ポイント：**
- 設定のバリデーションは「アプリ起動時に失敗させる」Fail Fast の典型
- 本番環境向けの追加ルール（デバッグ無効、強固な秘密鍵など）を設ける
- `errors.Join`（Go 1.20+）で複数のバリデーションエラーをまとめて報告できる

</details>

---

### 問題 10-6: シークレット管理（AWS Secrets Manager / Vault）

**問題：** 環境変数ではなく、AWS Secrets Manager からDBパスワードを取得する仕組みを実装してください。

<details>
<summary>解答</summary>

**Python（boto3）**
```python
import json
import boto3
from botocore.exceptions import ClientError

def get_secret(secret_name: str, region: str = "ap-northeast-1") -> dict:
    """AWS Secrets Manager からシークレットを取得"""
    client = boto3.client("secretsmanager", region_name=region)
    try:
        response = client.get_secret_value(SecretId=secret_name)
        return json.loads(response["SecretString"])
    except ClientError as e:
        if e.response["Error"]["Code"] == "ResourceNotFoundException":
            raise ValueError(f"Secret '{secret_name}' not found")
        raise

def load_db_config() -> dict:
    # ローカル開発は環境変数、本番はSecrets Manager
    import os
    if os.getenv("APP_ENV") == "production":
        secret = get_secret("myapp/production/db")
        return {
            "host": secret["host"],
            "port": secret["port"],
            "user": secret["username"],
            "password": secret["password"],
            "database": secret["dbname"],
        }
    else:
        return {
            "host": "localhost",
            "port": 5432,
            "user": os.getenv("DB_USER", "dev"),
            "password": os.getenv("DB_PASSWORD", "devpass"),
            "database": os.getenv("DB_NAME", "devdb"),
        }
```

**Go（aws-sdk-go-v2）**
```go
import (
    "context"
    "encoding/json"
    "os"

    "github.com/aws/aws-sdk-go-v2/config"
    "github.com/aws/aws-sdk-go-v2/service/secretsmanager"
)

type DBSecret struct {
    Host     string `json:"host"`
    Port     int    `json:"port"`
    Username string `json:"username"`
    Password string `json:"password"`
    DBName   string `json:"dbname"`
}

func getDBSecret(ctx context.Context, secretName string) (*DBSecret, error) {
    cfg, err := config.LoadDefaultConfig(ctx)
    if err != nil {
        return nil, err
    }
    client := secretsmanager.NewFromConfig(cfg)
    result, err := client.GetSecretValue(ctx, &secretsmanager.GetSecretValueInput{
        SecretId: &secretName,
    })
    if err != nil {
        return nil, err
    }
    var secret DBSecret
    return &secret, json.Unmarshal([]byte(*result.SecretString), &secret)
}

func buildDatabaseURL(ctx context.Context) (string, error) {
    if os.Getenv("APP_ENV") == "production" {
        s, err := getDBSecret(ctx, "myapp/production/db")
        if err != nil {
            return "", err
        }
        return fmt.Sprintf("postgresql://%s:%s@%s:%d/%s",
            s.Username, s.Password, s.Host, s.Port, s.DBName), nil
    }
    return os.Getenv("DATABASE_URL"), nil
}
```

**ポイント：**
- Secrets Manager を使うとパスワードの自動ローテーションができる
- IAMロールで認証するため、認証情報をコードに書かない
- **インフラ比喩：** Vault や K8s External Secrets Operator と同じ発想 — アプリが起動時に秘密情報を取得する

</details>
