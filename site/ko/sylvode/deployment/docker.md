---
title: Docker 배포
description: "Docker Compose 또는 Podman으로 Sylvode를 배포합니다. 번들 docker-compose.yml의 서비스, 설정 파일, 포트, 볼륨, 헬스 체크, 일반 작업을 다룹니다."
---

# Docker 배포

Sylvode는 PostgreSQL, API, 워커, MCP 서버, 프론트엔드를 실행하는 `docker-compose.yml`을 제공합니다. `scripts/start.sh`가 필요한 모든 것을 준비하고 실행합니다.

## 빠른 시작

```bash
git clone https://github.com/openprx/sylvode.git
cd sylvode
bash scripts/start.sh
```

첫 실행 시 스크립트는 `.env`와 두 설정 파일 `config/sylvode.compose.toml`, `config/sylvode.compose.mcp.toml`을 작성하고 검증한 뒤, 호스트에서 릴리스 바이너리를 빌드하고 `docker compose up -d --build`를 실행합니다. 자세한 내용은 [설치](../getting-started/installation#method-1-docker-compose-recommended)를, 파일에 대해서는 [설정](../configuration/#docker-compose-files)을 참조하세요.

## 이미지 빌드 방식

`api`, `worker`, `mcp-server` 이미지는 `Dockerfile.prebuilt`를 사용합니다. 이 파일은 호스트의 `target/release`에서 바이너리(`APP_BIN`)를 런타임 이미지(`RUNTIME_BASE`, `SYLVODE_RUNTIME_BASE`에서 지정)로 복사합니다. 런타임 이미지에는 호스트와 같거나 더 새로운 glibc가 있어야 합니다. Debian 호스트에서는 `scripts/start.sh`가 맞는 `debian:<codename>-slim`을 골라 `.env`에 저장합니다.

`frontend` 이미지는 `frontend/Dockerfile`로 빌드 컨테이너 안에서 Bun으로 빌드되고 nginx로 서빙됩니다. `SYLVODE_FRONTEND_DOCKERFILE=Dockerfile.prebuilt`를 지정하면 대신 기존 `frontend/build`를 서빙합니다.

## 서비스 아키텍처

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

상자 안의 포트는 컨테이너 포트입니다. 호스트 포트는 `${SYLVODE_BIND_HOST:-127.0.0.1}`에 공개되며, PostgreSQL은 공개되지 않습니다.

## 서비스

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

빈 `pgdata` 볼륨으로 처음 시작하면 PostgreSQL 이미지가 데이터베이스를 초기화하고 `migrations/`의 파일을 실행합니다. API도 시작할 때 누락된 마이그레이션을 적용합니다.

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

프론트엔드의 nginx가 `api:8080`으로 프록시하므로, 생성된 `config/sylvode.compose.toml`은 `bind_addr = "0.0.0.0:8080"`을 설정합니다.

### worker

```yaml
worker:
  command: ["/app/worker", "--config", "/app/config/sylvode.toml"]
  volumes:
    - ${SYLVODE_APP_CONFIG_PATH:-./config/sylvode.compose.toml}:/app/config/sylvode.toml:ro
    - ./uploads:/app/uploads
```

워커는 API와 같은 파일을 읽으며 포트를 공개하지 않습니다.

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

이 서비스의 파일에는 `[logging]`과 `[mcp]`만 있으며, `api_url = "http://api:8080"`이 지정됩니다. 모든 HTTP 요청은 호출자 자신의 봇 토큰을 포함해야 합니다. [MCP 서버](../mcp-server/#authentication)를 참조하세요.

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

### webhook (선택 사항)

`webhook` 서비스는 [Sylvode Webhook](/ko/sylvode-webhook/) 수신기를 실행하며, `connectors` 프로필에서만 시작됩니다:

```bash
docker compose --profile connectors up -d webhook
```

이 서비스는 `${SYLVODE_WEBHOOK_IMAGE:-ghcr.io/openprx/openpr-webhook:latest}`를 사용하고, `${SYLVODE_WEBHOOK_CONFIG:-./config/openpr-webhook.example.toml}`을 마운트하며, 포트 `9090`을 공개합니다. compose 파일은 여전히 레거시 이미지 이름을 사용하고 레거시 실행 파일 `/app/openpr-webhook`을 실행합니다. 이 실행 파일은 1.x 동안 계속 작동하며 stderr에 지원 중단 안내를 한 줄 출력합니다. 새 이름의 이미지를 받으려면 `SYLVODE_WEBHOOK_IMAGE=ghcr.io/openprx/sylvode-webhook:latest`를 설정하세요.

## 볼륨

| 볼륨 | 용도 |
|--------|---------|
| `pgdata` | PostgreSQL 데이터 |
| `./uploads` | 업로드된 파일 (생성된 파일의 `[storage] dir = "/app/uploads"`) |
| `./migrations` | 최초 데이터베이스 초기화용 SQL 마이그레이션 |
| `./config/*.toml` | 읽기 전용으로 마운트되는 설정 파일 |

컨테이너는 uid 1000으로 실행됩니다. `./uploads`나 설정 파일의 소유자가 다른 uid이면 `scripts/start.sh`가 경고합니다.

## 헬스 체크

| 서비스 | 검사 | 간격 |
|---------|-------|----------|
| `postgres` | `pg_isready -U openpr -d openpr` | 5s |
| `api` | `curl -f http://localhost:8080/health` | 10s |
| `mcp-server` | `curl -f http://localhost:8090/health` | 10s |
| `frontend` | `wget --spider http://127.0.0.1/health` | 30s |

## 일반 작업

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

`scripts/start.sh`는 `docker compose`를 실행하므로, Podman 호스트에서는 Podman 기반의 `docker` 명령과 compose 제공자를 준비하세요. podman-compose를 사용할 때 `SYLVODE_COMPOSE_STAGED=1 bash scripts/start.sh`는 한 번 빌드한 뒤 의존성 순서대로 서비스를 시작합니다. 프론트엔드의 nginx는 시작 시 컨테이너의 `/etc/resolv.conf`에서 DNS 리졸버를 가져오므로 Podman 전용 리졸버 설정은 필요 없습니다. 루트리스 Podman에서는 `scripts/start.sh`가 안내하는 대로 `podman unshare chown -R 1000:1000 uploads`로 `./uploads`의 소유권을 고치세요.

## 다음 단계

- [프로덕션 배포](./production) -- 리버스 프록시, HTTPS, 보안
- [설정](../configuration/) -- 설정 파일과 compose 변수
- [문제 해결](../troubleshooting/) -- 일반적인 문제
