# 5. 認証・JWT

> **インフラ視点の補足**  
> TLSの証明書や公開鍵基盤（PKI）を扱ったことがあれば、JWT の署名検証の概念は近いものがあります。JWT は「署名付きトークン」で、サーバーが秘密鍵で署名し、クライアントが持ち歩くことでセッション管理をステートレスにします。

---

### 問題 5-1: パスワードのハッシュ化

**問題：** ユーザーのパスワードを安全にハッシュ化し、検証する関数を実装してください。MD5やSHA256を使ってはいけない理由も説明してください。

<details>
<summary>解答</summary>

**Python**
```python
# pip install bcrypt
import bcrypt

def hash_password(plain: str) -> str:
    salt = bcrypt.gensalt(rounds=12)  # コスト係数（高いほど遅く安全）
    return bcrypt.hashpw(plain.encode(), salt).decode()

def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode(), hashed.encode())

hashed = hash_password("my-secret-password")
print(verify_password("my-secret-password", hashed))  # True
print(verify_password("wrong-password", hashed))       # False
```

**Go**
```go
import "golang.org/x/crypto/bcrypt"

func hashPassword(plain string) (string, error) {
    hash, err := bcrypt.GenerateFromPassword([]byte(plain), bcrypt.DefaultCost)
    return string(hash), err
}

func verifyPassword(plain, hashed string) bool {
    return bcrypt.CompareHashAndPassword([]byte(hashed), []byte(plain)) == nil
}
```

**MD5/SHA256 がダメな理由：**
- レインボーテーブル攻撃（事前計算済みハッシュとの照合）に脆弱
- 高速すぎる → 総当り攻撃（ブルートフォース）が現実的
- bcrypt はソルトを自動付与し、意図的に低速 → 攻撃コストが膨大

**ポイント：**
- `rounds=12` は1回のハッシュ計算に約100ms かかる設定 — ログイン試行に時間がかかるので攻撃が難しくなる
- **インフラ比喩：** SSHの公開鍵認証と同じ「一方向変換 + 照合」の考え方

</details>

---

### 問題 5-2: JWTの構造を理解する

**問題：** JWTをデコードして、ヘッダー・ペイロード・署名の3つの部分を取り出して出力してください（署名検証なし）。

<details>
<summary>解答</summary>

**Python**
```python
import base64
import json

def decode_jwt_without_verify(token: str) -> dict:
    parts = token.split(".")
    if len(parts) != 3:
        raise ValueError("JWTの形式が不正です")

    def decode_part(part: str) -> dict:
        # Base64 URLデコード（パディング補完）
        padded = part + "=" * (4 - len(part) % 4)
        return json.loads(base64.urlsafe_b64decode(padded))

    return {
        "header":    decode_part(parts[0]),
        "payload":   decode_part(parts[1]),
        "signature": parts[2],  # バイナリなのでそのまま
    }

token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyLTEiLCJyb2xlIjoiYWRtaW4ifQ.xxx"
result = decode_jwt_without_verify(token)
print(result["header"])   # {'alg': 'HS256', 'typ': 'JWT'}
print(result["payload"])  # {'sub': 'user-1', 'role': 'admin'}
```

**解説：JWTの構造**
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9   ← ヘッダー（Base64URL）
.
eyJzdWIiOiJ1c2VyLTEiLCJyb2xlIjoiYWRtaW4ifQ  ← ペイロード（Base64URL）
.
HMAC-SHA256(header + "." + payload, secret)  ← 署名
```

**ポイント：**
- JWT は**暗号化ではない** — Base64エンコードなので誰でも中身を読める
- 署名検証で「改ざんされていないか」を確認する仕組み
- 機密情報（パスワード、クレジットカード番号）はJWTペイロードに入れてはいけない

</details>

---

### 問題 5-3: JWTの発行と検証

**問題：** ユーザーIDとロールを含むJWTを発行し、検証する関数を実装してください。有効期限は1時間とします。

<details>
<summary>解答</summary>

**Python**
```python
# pip install python-jose[cryptography]
from datetime import datetime, timedelta, timezone
from jose import jwt, JWTError

SECRET_KEY = "your-secret-key-min-32-chars-long!!"
ALGORITHM = "HS256"

def create_token(user_id: str, role: str) -> str:
    payload = {
        "sub": user_id,
        "role": role,
        "exp": datetime.now(timezone.utc) + timedelta(hours=1),
        "iat": datetime.now(timezone.utc),
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def verify_token(token: str) -> dict:
    try:
        return jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
    except JWTError:
        raise ValueError("Invalid or expired token")

token = create_token("user-123", "admin")
print(verify_token(token))
```

**Go**
```go
import (
    "fmt"
    "time"
    "github.com/golang-jwt/jwt/v5"
)

var secretKey = []byte("your-secret-key-min-32-chars-long!!")

type Claims struct {
    UserID string `json:"sub"`
    Role   string `json:"role"`
    jwt.RegisteredClaims
}

func createToken(userID, role string) (string, error) {
    claims := Claims{
        UserID: userID,
        Role:   role,
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(time.Now().Add(time.Hour)),
            IssuedAt:  jwt.NewNumericDate(time.Now()),
        },
    }
    return jwt.NewWithClaims(jwt.SigningMethodHS256, claims).SignedString(secretKey)
}

func verifyToken(tokenStr string) (*Claims, error) {
    token, err := jwt.ParseWithClaims(tokenStr, &Claims{}, func(t *jwt.Token) (any, error) {
        if _, ok := t.Method.(*jwt.SigningMethodHMAC); !ok {
            return nil, fmt.Errorf("unexpected signing method")
        }
        return secretKey, nil
    })
    if err != nil {
        return nil, err
    }
    return token.Claims.(*Claims), nil
}
```

**ポイント：**
- `SECRET_KEY` は環境変数で管理し、コードにハードコードしない
- 署名アルゴリズムを検証しないと `alg: none` 攻撃を受ける可能性がある
- `exp`（有効期限）チェックはライブラリが自動で行う

</details>

---

### 問題 5-4: リフレッシュトークン

**問題：** アクセストークン（有効期限15分）とリフレッシュトークン（有効期限7日）の発行・更新の仕組みを実装してください。

<details>
<summary>解答</summary>

**Python**
```python
from datetime import datetime, timedelta, timezone
from jose import jwt, JWTError
import secrets

SECRET_KEY = "your-access-secret-key-min-32chars!"
REFRESH_SECRET_KEY = "your-refresh-secret-key-different!!"
ALGORITHM = "HS256"

# アクセストークン（短期）
def create_access_token(user_id: str) -> str:
    return jwt.encode({
        "sub": user_id,
        "type": "access",
        "exp": datetime.now(timezone.utc) + timedelta(minutes=15),
    }, SECRET_KEY, algorithm=ALGORITHM)

# リフレッシュトークン（長期）
def create_refresh_token(user_id: str) -> str:
    return jwt.encode({
        "sub": user_id,
        "type": "refresh",
        "jti": secrets.token_hex(16),  # 一意なID（失効管理に使う）
        "exp": datetime.now(timezone.utc) + timedelta(days=7),
    }, REFRESH_SECRET_KEY, algorithm=ALGORITHM)

def refresh_tokens(refresh_token: str) -> tuple[str, str]:
    try:
        payload = jwt.decode(refresh_token, REFRESH_SECRET_KEY, algorithms=[ALGORITHM])
        if payload.get("type") != "refresh":
            raise ValueError("Invalid token type")
        user_id = payload["sub"]
        # 本番では jti をDBで管理し、使用済みトークンを失効させる
        return create_access_token(user_id), create_refresh_token(user_id)
    except JWTError:
        raise ValueError("Invalid refresh token")
```

**Go**
```go
import (
    "errors"
    "time"
    "github.com/golang-jwt/jwt/v5"
)

var (
    accessSecret  = []byte("your-access-secret-key-min-32chars!")
    refreshSecret = []byte("your-refresh-secret-key-different!!")
)

type TokenClaims struct {
    UserID    string `json:"sub"`
    TokenType string `json:"type"`
    jwt.RegisteredClaims
}

func createAccessToken(userID string) (string, error) {
    claims := TokenClaims{
        UserID:    userID,
        TokenType: "access",
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(time.Now().Add(15 * time.Minute)),
        },
    }
    return jwt.NewWithClaims(jwt.SigningMethodHS256, claims).SignedString(accessSecret)
}

func createRefreshToken(userID string) (string, error) {
    claims := TokenClaims{
        UserID:    userID,
        TokenType: "refresh",
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(time.Now().Add(7 * 24 * time.Hour)),
        },
    }
    return jwt.NewWithClaims(jwt.SigningMethodHS256, claims).SignedString(refreshSecret)
}

func refreshTokens(refreshTokenStr string) (access, refresh string, err error) {
    token, err := jwt.ParseWithClaims(refreshTokenStr, &TokenClaims{},
        func(t *jwt.Token) (any, error) { return refreshSecret, nil })
    if err != nil {
        return "", "", err
    }
    claims, ok := token.Claims.(*TokenClaims)
    if !ok || claims.TokenType != "refresh" {
        return "", "", errors.New("invalid token type")
    }
    access, err = createAccessToken(claims.UserID)
    if err != nil {
        return "", "", err
    }
    refresh, err = createRefreshToken(claims.UserID)
    return
}
```

**ポイント：**
- アクセストークンを短期にすることで、漏洩時の被害を限定できる
- リフレッシュトークンは長期だが、DBで管理してログアウト時に失効させる
- アクセスとリフレッシュで別の秘密鍵を使うとリスクを分離できる

</details>

---

### 問題 5-5: 認証ミドルウェア

**問題：** `Authorization: Bearer <token>` ヘッダーを検証し、無効なら401を返すミドルウェアを実装してください。

<details>
<summary>解答</summary>

**Python（FastAPI）**
```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

security = HTTPBearer()

def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security)
) -> dict:
    try:
        return verify_token(credentials.credentials)
    except ValueError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication credentials",
            headers={"WWW-Authenticate": "Bearer"},
        )

@app.get("/me")
def get_me(current_user: dict = Depends(get_current_user)):
    return {"user_id": current_user["sub"], "role": current_user["role"]}
```

**Go**
```go
import (
    "context"
    "net/http"
    "strings"
)

type contextKey string
const userKey contextKey = "user"

func authMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        authHeader := r.Header.Get("Authorization")
        if !strings.HasPrefix(authHeader, "Bearer ") {
            http.Error(w, `{"error":"unauthorized"}`, http.StatusUnauthorized)
            return
        }
        claims, err := verifyToken(strings.TrimPrefix(authHeader, "Bearer "))
        if err != nil {
            http.Error(w, `{"error":"invalid token"}`, http.StatusUnauthorized)
            return
        }
        ctx := context.WithValue(r.Context(), userKey, claims)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

func meHandler(w http.ResponseWriter, r *http.Request) {
    claims := r.Context().Value(userKey).(*Claims)
    respond(w, http.StatusOK, map[string]string{"user_id": claims.UserID})
}
```

**ポイント：**
- `context.WithValue` でリクエストスコープのユーザー情報をハンドラに渡す
- context キーは型付きにすることで衝突を防ぐ（`type contextKey string` を使う）

</details>

---

### 問題 5-6: ロールベースアクセス制御（RBAC）

**問題：** `admin` ロールのみが `DELETE /servers/{id}` にアクセスできるよう、ロールチェックミドルウェアを実装してください。

<details>
<summary>解答</summary>

**Python（FastAPI）**
```python
from fastapi import Depends, HTTPException, status
from typing import Callable

def require_role(role: str) -> Callable:
    def dependency(current_user: dict = Depends(get_current_user)) -> dict:
        if current_user.get("role") != role:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"'{role}' role required",
            )
        return current_user
    return dependency

# 管理者のみアクセス可能
@app.delete("/servers/{server_id}", status_code=204)
def delete_server(
    server_id: str,
    _: dict = Depends(require_role("admin")),
):
    pass

# 複数ロールを許可する場合
def require_any_role(*roles: str) -> Callable:
    def dependency(current_user: dict = Depends(get_current_user)) -> dict:
        if current_user.get("role") not in roles:
            raise HTTPException(status_code=403, detail="Insufficient permissions")
        return current_user
    return dependency
```

**Go**
```go
func requireRole(role string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            claims, ok := r.Context().Value(userKey).(*Claims)
            if !ok {
                http.Error(w, `{"error":"unauthorized"}`, http.StatusUnauthorized)
                return
            }
            if claims.Role != role {
                http.Error(w, `{"error":"forbidden"}`, http.StatusForbidden)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}

func main() {
    mux := http.NewServeMux()
    // authMiddleware の後に requireRole を適用
    protected := authMiddleware(mux)
    adminOnly := requireRole("admin")(protected)

    mux.HandleFunc("DELETE /servers/{id}", deleteServer)
    http.ListenAndServe(":8080", adminOnly)
}
```

**ポイント：**
- 401 Unauthorized = 認証されていない（誰かわからない）
- 403 Forbidden = 認証はされているが権限がない（誰かはわかる）
- この違いを正しく使い分けることが重要

</details>

---

### 問題 5-7: APIキー認証

**問題：** JWTではなく、`X-API-Key` ヘッダーでAPIキー認証を行うミドルウェアを実装してください。

<details>
<summary>解答</summary>

**Python（FastAPI）**
```python
from fastapi import FastAPI, Request, HTTPException, Security
from fastapi.security import APIKeyHeader

app = FastAPI()
api_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)

# 本番ではDBやシークレットマネージャから取得する
VALID_API_KEYS = {
    "key-abc-123": {"name": "monitoring-service", "role": "read-only"},
    "key-xyz-789": {"name": "deploy-bot", "role": "admin"},
}

def get_api_key_client(api_key: str = Security(api_key_header)) -> dict:
    if api_key is None or api_key not in VALID_API_KEYS:
        raise HTTPException(
            status_code=401,
            detail="Invalid API Key",
            headers={"WWW-Authenticate": "ApiKey"},
        )
    return VALID_API_KEYS[api_key]

@app.get("/servers")
def list_servers(client: dict = Depends(get_api_key_client)):
    return {"client": client["name"], "servers": []}
```

**Go**
```go
var validAPIKeys = map[string]string{
    "key-abc-123": "monitoring-service",
    "key-xyz-789": "deploy-bot",
}

func apiKeyMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        key := r.Header.Get("X-API-Key")
        client, ok := validAPIKeys[key]
        if !ok {
            http.Error(w, `{"error":"invalid API key"}`, http.StatusUnauthorized)
            return
        }
        ctx := context.WithValue(r.Context(), "client", client)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

**ポイント：**
- APIキー認証はマシン間通信（M2M）に向いている
- APIキーはDBに保存し、ハッシュ化して保管する（平文保存しない）
- `X-API-Key` ヘッダーはOAuthの `Authorization: Bearer` と使い分ける

</details>

---

### 問題 5-8: パスワードリセットフロー

**問題：** パスワードリセットのフローを実装してください。
1. メールアドレスを受け取り、リセット用トークンを発行（有効期限1時間）
2. トークンを検証して新しいパスワードを設定

<details>
<summary>解答</summary>

**Python**
```python
import secrets
from datetime import datetime, timedelta, timezone
from jose import jwt, JWTError

RESET_SECRET = "reset-secret-key-min-32-chars-long!!"
ALGORITHM = "HS256"

def create_password_reset_token(email: str) -> str:
    """パスワードリセット用の一時トークンを発行"""
    payload = {
        "sub": email,
        "type": "password_reset",
        "jti": secrets.token_hex(16),  # 一度しか使えないようにする
        "exp": datetime.now(timezone.utc) + timedelta(hours=1),
    }
    return jwt.encode(payload, RESET_SECRET, algorithm=ALGORITHM)

def verify_reset_token(token: str) -> str:
    """トークンを検証してメールアドレスを返す"""
    try:
        payload = jwt.decode(token, RESET_SECRET, algorithms=[ALGORITHM])
        if payload.get("type") != "password_reset":
            raise ValueError("Invalid token type")
        return payload["sub"]  # メールアドレス
    except JWTError:
        raise ValueError("Invalid or expired reset token")

def reset_password(token: str, new_password: str) -> None:
    email = verify_reset_token(token)
    hashed = hash_password(new_password)
    # DBでユーザーのパスワードを更新
    # update_user_password(email, hashed)
    # 本番では jti をDBで管理し、使用済みトークンを無効化する
    print(f"{email} のパスワードをリセットしました")
```

**ポイント：**
- リセットトークンは使い捨て — `jti`（JWT ID）をDBで管理して二重使用を防ぐ
- リセットメールの送信にはメールアドレスの存在確認をしない（ユーザー列挙攻撃対策）
- トークンの有効期限は短く（15分〜1時間）

</details>
