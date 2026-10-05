---
title: Развёртывание в Docker
description: Разверните Sylvode с помощью Docker Compose или Podman. Сервисы, файлы конфигурации, порты, тома, проверки работоспособности и типовые операции входящего в комплект docker-compose.yml.
---

# Развёртывание в Docker

Sylvode поставляется с `docker-compose.yml`, который запускает PostgreSQL, API, worker, MCP-сервер и фронтенд. `scripts/start.sh` подготавливает всё необходимое и запускает стек.

## Быстрый старт

```bash
git clone https://github.com/openprx/sylvode.git
cd sylvode
bash scripts/start.sh
```

При первом запуске скрипт записывает `.env` и два файла конфигурации `config/sylvode.compose.toml` и `config/sylvode.compose.mcp.toml`, проверяет их, собирает release-бинарные файлы на хосте и запускает `docker compose up -d --build`. Подробности см. в разделе [Установка](../getting-started/installation#method-1-docker-compose-recommended), а описание файлов — в разделе [Конфигурация](../configuration/#docker-compose-files).

## Как собираются образы

Образы `api`, `worker` и `mcp-server` используют `Dockerfile.prebuilt`, который копирует бинарный файл из `target/release` на хосте (`APP_BIN`) в образ среды выполнения (`RUNTIME_BASE`, из `SYLVODE_RUNTIME_BASE`). Образ среды выполнения должен содержать glibc не старее, чем на хосте; на хостах Debian `scripts/start.sh` выбирает подходящий `debian:<codename>-slim` и сохраняет его в `.env`.

Образ `frontend` собирается из `frontend/Dockerfile` с Bun внутри контейнера сборки и раздаётся nginx. `SYLVODE_FRONTEND_DOCKERFILE=Dockerfile.prebuilt` вместо этого раздаёт уже существующий `frontend/build`.

## Архитектура сервисов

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

Порты внутри блоков — порты контейнеров. Порты хоста публикуются на `${SYLVODE_BIND_HOST:-127.0.0.1}`; PostgreSQL не публикуется.

## Сервисы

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

При первом запуске с пустым томом `pgdata` образ PostgreSQL инициализирует базу данных и выполняет файлы из `migrations/`. API также применяет все недостающие миграции при запуске.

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

Сгенерированный `config/sylvode.compose.toml` задаёт `bind_addr = "0.0.0.0:8080"`, потому что nginx фронтенда проксирует на `api:8080`.

### worker

```yaml
worker:
  command: ["/app/worker", "--config", "/app/config/sylvode.toml"]
  volumes:
    - ${SYLVODE_APP_CONFIG_PATH:-./config/sylvode.compose.toml}:/app/config/sylvode.toml:ro
    - ./uploads:/app/uploads
```

Worker читает тот же файл, что и API, и не публикует портов.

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

Его файл содержит только `[logging]` и `[mcp]`, с `api_url = "http://api:8080"`. Каждый HTTP-запрос должен содержать собственный токен бота вызывающего; см. [MCP-сервер](../mcp-server/#authentication).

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

### webhook (необязательный)

Сервис `webhook` запускает приёмник [Sylvode Webhook](/ru/sylvode-webhook/) и стартует только с профилем `connectors`:

```bash
docker compose --profile connectors up -d webhook
```

Он использует `${SYLVODE_WEBHOOK_IMAGE:-ghcr.io/openprx/openpr-webhook:latest}`, монтирует `${SYLVODE_WEBHOOK_CONFIG:-./config/openpr-webhook.example.toml}` и публикует порт `9090`. Compose-файл всё ещё ссылается на устаревший образ и запускает устаревший исполняемый файл `/app/openpr-webhook`, который работает на протяжении всей линейки 1.x и выводит строку об устаревании в stderr; задайте `SYLVODE_WEBHOOK_IMAGE=ghcr.io/openprx/sylvode-webhook:latest`, чтобы загружать образ под новым именем.

## Тома

| Том | Назначение |
|-----|------------|
| `pgdata` | Данные PostgreSQL |
| `./uploads` | Загруженные файлы (`[storage] dir = "/app/uploads"` в сгенерированном файле) |
| `./migrations` | SQL-миграции для первой инициализации базы данных |
| `./config/*.toml` | Файлы конфигурации, монтируются только для чтения |

Контейнеры работают с uid 1000; `scripts/start.sh` предупреждает, если `./uploads` или файлы конфигурации принадлежат другому uid.

## Проверки работоспособности

| Сервис | Проверка | Интервал |
|--------|----------|----------|
| `postgres` | `pg_isready -U openpr -d openpr` | 5s |
| `api` | `curl -f http://localhost:8080/health` | 10s |
| `mcp-server` | `curl -f http://localhost:8090/health` | 10s |
| `frontend` | `wget --spider http://127.0.0.1/health` | 30s |

## Типовые операции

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

`scripts/start.sh` запускает `docker compose`; на хосте с Podman предоставьте команду `docker`, работающую через Podman, и провайдер compose. С podman-compose команда `SYLVODE_COMPOSE_STAGED=1 bash scripts/start.sh` выполняет сборку один раз и запускает сервисы в порядке зависимостей. nginx фронтенда при запуске берёт DNS-резолвер из `/etc/resolv.conf` контейнера, поэтому специальная настройка резолвера для Podman не нужна. При rootless Podman исправьте владельца `./uploads` командой `podman unshare chown -R 1000:1000 uploads`, как предлагает `scripts/start.sh`.

## Следующие шаги

- [Продакшен-развёртывание](./production) -- Обратный прокси, HTTPS и безопасность
- [Конфигурация](../configuration/) -- Файл конфигурации и переменные compose
- [Устранение неполадок](../troubleshooting/) -- Типичные проблемы
