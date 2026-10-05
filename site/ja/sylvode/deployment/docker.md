---
title: Dockerデプロイメント
description: "Docker ComposeまたはPodmanでSylvodeをデプロイします。同梱のdocker-compose.ymlのサービス、設定ファイル、ポート、ボリューム、ヘルスチェック、一般的な操作を説明します。"
---

# Dockerデプロイメント

Sylvodeには、PostgreSQL、API、ワーカー、MCPサーバー、フロントエンドを実行する `docker-compose.yml` が同梱されています。`scripts/start.sh` が必要なものをすべて準備し、起動します。

## クイックスタート

```bash
git clone https://github.com/openprx/sylvode.git
cd sylvode
bash scripts/start.sh
```

初回実行時、スクリプトは `.env` と2つの設定ファイル `config/sylvode.compose.toml`、`config/sylvode.compose.mcp.toml` を書き出して検証し、ホスト上でリリースバイナリをビルドしてから `docker compose up -d --build` を実行します。詳細は [インストール](../getting-started/installation#method-1-docker-compose-recommended) を、ファイルについては [設定](../configuration/#docker-compose-files) を参照してください。

## イメージのビルド方法

`api`、`worker`、`mcp-server` の各イメージは `Dockerfile.prebuilt` を使用します。これはホストの `target/release` にあるバイナリ（`APP_BIN`）をランタイムイメージ（`RUNTIME_BASE`、`SYLVODE_RUNTIME_BASE` から指定）にコピーするものです。ランタイムイメージにはホスト以上に新しいglibcが含まれている必要があります。Debianホストでは、`scripts/start.sh` が対応する `debian:<codename>-slim` を選んで `.env` に保存します。

`frontend` イメージは `frontend/Dockerfile` から、ビルドコンテナ内のBunでビルドされ、nginxで配信されます。`SYLVODE_FRONTEND_DOCKERFILE=Dockerfile.prebuilt` を指定すると、代わりに既存の `frontend/build` を配信します。

## サービスアーキテクチャ

```mermaid
graph LR
    subgraph Docker["Compose network openpr-network"]
        PG["postgres<br/>:5432"]
        API["api<br/>:8080"]
        WORKER["worker"]
        MCP["mcp-server<br/>:8090"]
        FE["frontend<br/>nginx :80"]
    end

    API --> PG
    WORKER --> PG
    MCP --> API
    FE -->|"/api"| API

    USER["Browser"] -->|"host :3000"| FE
    AIBOT["AI assistants"] -->|"host :8090"| MCP
    CLIENT["API clients"] -->|"host :8081"| API
```

ボックス内のポートはコンテナポートです。ホストポートは `${SYLVODE_BIND_HOST:-127.0.0.1}` で公開されます。PostgreSQLは公開されません。

## サービス

### postgres

```yaml
postgres:
  image: postgres:16
  environment:
    POSTGRES_DB: openpr
    POSTGRES_USER: openpr
    POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD for PostgreSQL}
  expose:
    - "5432"
  volumes:
    - pgdata:/var/lib/postgresql/data
    - ./migrations:/docker-entrypoint-initdb.d
```

空の `pgdata` ボリュームで初めて起動すると、PostgreSQLイメージがデータベースを初期化し、`migrations/` 内のファイルを実行します。APIも起動時に未適用のマイグレーションを適用します。

### api

```yaml
api:
  build:
    context: .
    dockerfile: Dockerfile.prebuilt
    args:
      RUNTIME_BASE: ${SYLVODE_RUNTIME_BASE:-debian:bookworm-slim}
      APP_BIN: api
  command: ["/app/api", "--config", "/app/config/sylvode.toml"]
  ports:
    - "${SYLVODE_BIND_HOST:-127.0.0.1}:${SYLVODE_API_PORT:-8081}:8080"
  volumes:
    - ${SYLVODE_APP_CONFIG_PATH:-./config/sylvode.compose.toml}:/app/config/sylvode.toml:ro
    - ./uploads:/app/uploads
  depends_on:
    postgres:
      condition: service_healthy
```

フロントエンドのnginxが `api:8080` へプロキシするため、生成される `config/sylvode.compose.toml` は `bind_addr = "0.0.0.0:8080"` を設定します。

### worker

```yaml
worker:
  command: ["/app/worker", "--config", "/app/config/sylvode.toml"]
  volumes:
    - ${SYLVODE_APP_CONFIG_PATH:-./config/sylvode.compose.toml}:/app/config/sylvode.toml:ro
    - ./uploads:/app/uploads
```

ワーカーはAPIと同じファイルを読み込み、ポートは公開しません。

### mcp-server

```yaml
mcp-server:
  command:
    - "/app/mcp-server"
    - "serve"
    - "--config"
    - "/app/config/sylvode.toml"
    - "--transport"
    - "http"
    - "--bind-addr"
    - "0.0.0.0:8090"
  ports:
    - "${SYLVODE_BIND_HOST:-127.0.0.1}:${SYLVODE_MCP_PORT:-8090}:8090"
  volumes:
    - ${SYLVODE_MCP_CONFIG_PATH:-./config/sylvode.compose.mcp.toml}:/app/config/sylvode.toml:ro
  depends_on:
    api:
      condition: service_healthy
```

このファイルには `[logging]` と `[mcp]` のみが含まれ、`api_url = "http://api:8080"` が指定されています。すべてのHTTPリクエストには呼び出し元自身のボットトークンが必要です。[MCPサーバー](../mcp-server/#authentication) を参照してください。

### frontend

```yaml
frontend:
  build:
    context: ./frontend
    dockerfile: ${SYLVODE_FRONTEND_DOCKERFILE:-Dockerfile}
  ports:
    - "${SYLVODE_BIND_HOST:-127.0.0.1}:${SYLVODE_FRONTEND_PORT:-3000}:80"
  depends_on:
    api:
      condition: service_healthy
```

### webhook（任意）

`webhook` サービスは [Sylvode Webhook](/ja/sylvode-webhook/) レシーバーを実行し、`connectors` プロファイルを指定した場合のみ起動します：

```bash
docker compose --profile connectors up -d webhook
```

`${SYLVODE_WEBHOOK_IMAGE:-ghcr.io/openprx/openpr-webhook:latest}` を使用し、`${SYLVODE_WEBHOOK_CONFIG:-./config/openpr-webhook.example.toml}` をマウントして、ポート `9090` を公開します。compose ファイルは現在もレガシーのイメージ名を指定し、レガシーの `/app/openpr-webhook` 実行ファイルを起動します。これは 1.x の間は動作し、stderr に非推奨の通知を 1 行出力します。新しい名前のイメージを取得するには `SYLVODE_WEBHOOK_IMAGE=ghcr.io/openprx/sylvode-webhook:latest` を設定してください。

## ボリューム

| ボリューム | 用途 |
|--------|---------|
| `pgdata` | PostgreSQLのデータ |
| `./uploads` | アップロードされたファイル（生成されるファイルでは `[storage] dir = "/app/uploads"`） |
| `./migrations` | データベース初回初期化用のSQLマイグレーション |
| `./config/*.toml` | 設定ファイル（読み取り専用でマウント） |

コンテナはuid 1000で実行されます。`./uploads` や設定ファイルが別のuidの所有になっている場合、`scripts/start.sh` が警告を出します。

## ヘルスチェック

| サービス | チェック | 間隔 |
|---------|-------|----------|
| `postgres` | `pg_isready -U openpr -d openpr` | 5s |
| `api` | `curl -f http://localhost:8080/health` | 10s |
| `mcp-server` | `curl -f http://localhost:8090/health` | 10s |
| `frontend` | `wget --spider http://127.0.0.1/health` | 30s |

## 一般的な操作

```bash
# View logs
docker compose logs -f api
docker compose logs -f mcp-server

# Restart a service
docker compose restart api

# Rebuild the binaries and restart
cargo build --workspace --release
docker compose up -d --build api

# Stop all services
docker compose down

# Stop and remove volumes (WARNING: deletes the database)
docker compose down -v

# Open psql in the database container
docker compose exec postgres psql -U openpr -d openpr

# Validate the configuration files without starting anything
bash scripts/start.sh --check-config
```

## Podman

`scripts/start.sh` は `docker compose` を実行します。Podmanホストでは、Podmanを基盤とする `docker` コマンドとComposeプロバイダーを用意してください。podman-composeでは、`SYLVODE_COMPOSE_STAGED=1 bash scripts/start.sh` が一度だけビルドし、依存関係の順にサービスを起動します。フロントエンドのnginxは起動時にコンテナの `/etc/resolv.conf` からDNSリゾルバーを取得するため、Podman固有のリゾルバー設定は不要です。rootless Podmanでは、`scripts/start.sh` の提案どおり `podman unshare chown -R 1000:1000 uploads` で `./uploads` の所有権を修正してください。

## 次のステップ

- [プロダクションデプロイメント](./production) -- リバースプロキシ、HTTPS、セキュリティ
- [設定](../configuration/) -- 設定ファイルとCompose変数
- [トラブルシューティング](../troubleshooting/) -- よくある問題
