---
title: 認証
description: "Sylvodeはユーザー向けにJWTのアクセストークンとリフレッシュトークンを、AIアシスタント、MCPサーバー、CLI向けにワークスペースのボットトークンを使用します。登録、ログイン、リフレッシュ、ログアウト、ボットトークンについて説明します。"
---

# 認証

Sylvodeはユーザー向けに**JWTのアクセストークンとリフレッシュトークン**を、AIアシスタント、MCPサーバー、`sylvode` CLI、その他の自動化向けに**ボットトークン**を使用します。

## ユーザー認証（JWT）

### 登録

`POST /api/v1/auth/register`は`email`、`name`、`password`（8文字以上）を受け取ります：

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "name": "Jane Doe",
    "password": "SecurePassword123"
  }'
```

レスポンス：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "name": "Jane Doe",
      "role": "admin"
    },
    "tokens": {
      "access_token": "eyJ...",
      "refresh_token": "eyJ...",
      "token_type": "Bearer",
      "access_expires_in": 1296000,
      "refresh_expires_in": 1728000
    }
  }
}
```

レスポンスはアクセストークンとリフレッシュトークンをCookieとしても設定します。

::: tip 登録できるユーザー
データベースにユーザーが1人もいない間は登録が開放されており、新しいアカウントにはシステムロール`admin`が付与されます。それ以降は、リクエストにシステム管理者のアクセストークンが必要になり、新しいアカウントにはロール`user`が付与されます。Web UIにはサインアップページがなく、管理者が**Admin → Users**でアカウントを作成します。
:::

### ログイン

```bash
curl -X POST http://localhost:8081/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePassword123"
  }'
```

レスポンスは登録時のレスポンスと同じ形式で、`role`を含む`user`と`tokens`を返します。ボットユーザーはログインできません。

### アクセストークンの使用

アクセストークンは`Authorization`ヘッダーで送信します：

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/workspaces
```

### トークンのリフレッシュ

アクセストークンの期限が切れたら、リフレッシュトークンを使って新しいペアを取得します。リフレッシュトークンはリクエストボディで送るか、ブラウザからは`refresh_token` Cookieとして送ることができます：

```bash
curl -X POST http://localhost:8081/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "eyJ..."}'
```

### 現在のユーザー

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/auth/me
```

`role`（`admin`または`user`）を含む現在のユーザーを返します。

## トークン設定

トークンの署名と有効期間は、環境変数ではなく設定ファイルの`[auth]`セクションで設定します：

| キー | デフォルト | 説明 |
|-----|---------|-------------|
| `jwt_secret` | なし（**必須**） | すべてのアクセストークンとリフレッシュトークンに署名します。16文字以上で、64文字の16進数を推奨 |
| `access_ttl_seconds` | `1296000`（15日） | アクセストークンの有効期間 |
| `refresh_ttl_seconds` | `1728000`（20日） | リフレッシュトークンの有効期間 |

```toml
[auth]
jwt_secret = "<output of openssl rand -hex 32>"
access_ttl_seconds = 86400
refresh_ttl_seconds = 1728000
```

::: danger プロダクションセキュリティ
`jwt_secret`は`openssl rand -hex 32`で生成し、秘密にしてください。変更すると発行済みのすべてのトークンが無効になります。プレースホルダーの値は起動時に拒否されます。
:::

## ボットトークン認証

ボットトークンはAIアシスタントと自動化ツールを認証します。1つのワークスペースに属し、`opr_`プレフィックスを使用します。

### ボットトークンの作成

ワークスペースのオーナーと管理者は、Web UI（**Workspace → Members**）またはAPIでボットトークンを作成します：

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "rest"}'
```

レスポンスには生の`token`が一度だけ含まれます。

### ボットトークンの使用

ボットトークンはアクセストークンと同じ方法で送信します：

```bash
curl -H "Authorization: Bearer opr_abc123..." \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

### ボットトークンのプロパティ

| プロパティ | 説明 |
|----------|-------------|
| プレフィックス | `opr_` |
| スコープ | 1つのワークスペース |
| 権限 | `read`（安全なHTTPメソッド。デフォルト）、`write`（安全でないメソッドを追加）、`admin`（ワークスペース管理者としても扱われる） |
| トランスポートサーフェス | `rest`（デフォルト）、`mcp_http`、`mcp_sse`、`mcp_stdio`、`cli`、`cli_tools_call`のいずれか。それ以外のトランスポートではトークンは拒否されます |
| 有効期限 | 任意の`expires_at` |
| アイデンティティ | ボットユーザーを作成し、操作はそのボットの名前で記録されます |

Web UIで作成したトークンは`rest`サーフェスを使用します。MCPサーバーとCLIについては[ボットトークン](../workspace/members#bot-tokens)を参照してください。

## 認証エンドポイントまとめ

| エンドポイント | メソッド | 説明 |
|----------|--------|-------------|
| `/api/v1/auth/register` | POST | アカウントを作成。ユーザーが 1 人も存在しない間は誰でも利用でき、それ以降はシステム管理者のトークンが必要 |
| `/api/v1/auth/login` | POST | ログインしてトークンを取得 |
| `/api/v1/auth/refresh` | POST | トークンペアをリフレッシュ |
| `/api/v1/auth/logout` | POST | ログアウト |
| `/api/v1/auth/me` | GET | 現在のユーザー |
| `/api/v1/auth/me/profile` | PUT | 名前、メールアドレス、アバターを更新 |
| `/api/v1/auth/me/password` | PUT | パスワードを変更 |
| `/api/v1/auth/me/preferences` | GET, PUT | 通知設定 |

## 次のステップ

- [エンドポイントリファレンス](./endpoints) -- エンドポイント一覧
- [MCPサーバー](../mcp-server/) -- MCPでのボットトークン
- [メンバーと権限](../workspace/members) -- ロール
