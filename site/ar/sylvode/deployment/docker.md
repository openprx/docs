---
title: النشر عبر Docker
description: انشر Sylvode باستخدام Docker Compose أو Podman. الخدمات وملفات الإعدادات والمنافذ ووحدات التخزين وفحوص السلامة والعمليات الشائعة لملف docker-compose.yml المرفق.
---

# النشر عبر Docker

يأتي Sylvode مع ملف `docker-compose.yml` يشغّل PostgreSQL والـ API والـ worker وخادم MCP والواجهة الأمامية. يجهّز `scripts/start.sh` كل ما يحتاجه ثم يشغّله.

## البدء السريع

```bash
git clone https://github.com/openprx/sylvode.git
cd sylvode
bash scripts/start.sh
```

في التشغيل الأول، يكتب السكربت `.env` وملفَي الإعدادات `config/sylvode.compose.toml` و`config/sylvode.compose.mcp.toml`، ويتحقق منها، ويبني الملفات التنفيذية بنمط release على المضيف، ثم يشغّل `docker compose up -d --build`. راجع [التثبيت](../getting-started/installation#method-1-docker-compose-recommended) للتفاصيل و[الإعدادات](../configuration/#docker-compose-files) للملفات.

## كيف تُبنى الصور

تستخدم الصور `api` و`worker` و`mcp-server` الملف `Dockerfile.prebuilt`، الذي ينسخ ملفًا تنفيذيًا من `target/release` على المضيف (`APP_BIN`) إلى صورة تشغيل (`RUNTIME_BASE`، المأخوذة من `SYLVODE_RUNTIME_BASE`). يجب أن تتضمن صورة التشغيل glibc لا يقل حداثة عن الموجود على المضيف؛ وعلى مضيفات Debian يختار `scripts/start.sh` صورة `debian:<codename>-slim` مطابقة ويخزّنها في `.env`.

تُبنى صورة `frontend` من `frontend/Dockerfile` باستخدام Bun داخل حاوية البناء، ويقدّمها nginx. يؤدي `SYLVODE_FRONTEND_DOCKERFILE=Dockerfile.prebuilt` إلى تقديم مجلد `frontend/build` موجود مسبقًا بدلًا من ذلك.

## بنية الخدمات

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

المنافذ داخل المربعات هي منافذ الحاويات. تُنشر منافذ المضيف على `${SYLVODE_BIND_HOST:-127.0.0.1}`؛ ولا يُنشر PostgreSQL.

## الخدمات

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

عند أول تشغيل لوحدة تخزين `pgdata` فارغة، تهيّئ صورة PostgreSQL قاعدة البيانات وتشغّل الملفات الموجودة في `migrations/`. ويطبّق الـ API أيضًا أي ترحيل ناقص عند بدء تشغيله.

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

يعيّن الملف المُنشأ `config/sylvode.compose.toml` القيمة `bind_addr = "0.0.0.0:8080"` لأن nginx الخاص بالواجهة الأمامية يمرّر الطلبات إلى `api:8080`.

### worker

```yaml
worker:
  command: ["/app/worker", "--config", "/app/config/sylvode.toml"]
  volumes:
    - ${SYLVODE_APP_CONFIG_PATH:-./config/sylvode.compose.toml}:/app/config/sylvode.toml:ro
    - ./uploads:/app/uploads
```

يقرأ الـ worker الملف نفسه الذي يقرؤه الـ API ولا ينشر أي منفذ.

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

لا يحمل ملفه إلا `[logging]` و`[mcp]`، مع `api_url = "http://api:8080"`. يجب أن يحمل كل طلب HTTP رمز البوت الخاص بالمستدعي نفسه؛ راجع [خادم MCP](../mcp-server/#authentication).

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

### webhook (اختياري)

تشغّل الخدمة `webhook` مستقبِل [Sylvode Webhook](/ar/sylvode-webhook/) ولا تبدأ إلا مع الملف الشخصي `connectors`:

```bash
docker compose --profile connectors up -d webhook
```

تستخدم `${SYLVODE_WEBHOOK_IMAGE:-ghcr.io/openprx/openpr-webhook:latest}`، وتركّب `${SYLVODE_WEBHOOK_CONFIG:-./config/openpr-webhook.example.toml}`، وتنشر المنفذ `9090`. لا يزال ملف compose يسمّي الصورة القديمة ويشغّل الملف التنفيذي القديم `/app/openpr-webhook`، الذي يعمل طوال 1.x ويكتب سطر إهمال إلى stderr؛ عيّن `SYLVODE_WEBHOOK_IMAGE=ghcr.io/openprx/sylvode-webhook:latest` لسحب الصورة باسمها الجديد.

## وحدات التخزين

| وحدة التخزين | الغرض |
|--------|---------|
| `pgdata` | بيانات PostgreSQL |
| `./uploads` | الملفات المرفوعة (`[storage] dir = "/app/uploads"` في الملف المُنشأ) |
| `./migrations` | ترحيلات SQL للتهيئة الأولى لقاعدة البيانات |
| `./config/*.toml` | ملفات الإعدادات، مركّبة للقراءة فقط |

تعمل الحاويات بالمعرّف uid 1000؛ ويحذّر `scripts/start.sh` عندما يكون `./uploads` أو ملفات الإعدادات مملوكة لمعرّف uid آخر.

## فحوص السلامة

| الخدمة | الفحص | الفاصل الزمني |
|---------|-------|----------|
| `postgres` | `pg_isready -U openpr -d openpr` | 5s |
| `api` | `curl -f http://localhost:8080/health` | 10s |
| `mcp-server` | `curl -f http://localhost:8090/health` | 10s |
| `frontend` | `wget --spider http://127.0.0.1/health` | 30s |

## العمليات الشائعة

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

يشغّل `scripts/start.sh` الأمر `docker compose`؛ على مضيف Podman، وفّر أمر `docker` مدعومًا بـ Podman ومزوّد compose. مع podman-compose، يبني `SYLVODE_COMPOSE_STAGED=1 bash scripts/start.sh` مرة واحدة ويشغّل الخدمات وفق ترتيب الاعتماديات. يأخذ nginx الخاص بالواجهة الأمامية محلّل DNS الخاص به من ملف `/etc/resolv.conf` في الحاوية عند البدء، لذا لا حاجة إلى أي إعداد محلّل خاص بـ Podman. في Podman بدون صلاحيات الجذر، أصلح ملكية `./uploads` باستخدام `podman unshare chown -R 1000:1000 uploads`، كما يقترح `scripts/start.sh`.

## الخطوات التالية

- [النشر في بيئة الإنتاج](./production) -- الوكيل العكسي وHTTPS والأمان
- [الإعدادات](../configuration/) -- ملف الإعدادات ومتغيرات compose
- [استكشاف الأخطاء وإصلاحها](../troubleshooting/) -- المشكلات الشائعة
