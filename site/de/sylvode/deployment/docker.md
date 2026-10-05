---
title: Docker-Bereitstellung
description: "Sylvode mit Docker Compose oder Podman bereitstellen. Dienste, Konfigurationsdateien, Ports, Volumes, Health-Checks und gängige Abläufe der mitgelieferten docker-compose.yml."
---

# Docker-Bereitstellung

Sylvode liefert eine `docker-compose.yml` mit, die PostgreSQL, die API, den Worker, den MCP-Server und das Frontend betreibt. `scripts/start.sh` bereitet alles Nötige vor und startet es.

## Schnellstart

```bash
git clone https://github.com/openprx/sylvode.git
cd sylvode
bash scripts/start.sh
```

Beim ersten Lauf schreibt das Skript `.env` und die beiden Konfigurationsdateien `config/sylvode.compose.toml` und `config/sylvode.compose.mcp.toml`, prüft sie, baut die Release-Binaries auf dem Host und führt `docker compose up -d --build` aus. Einzelheiten finden Sie unter [Installation](../getting-started/installation#method-1-docker-compose-recommended), die Dateien unter [Konfiguration](../configuration/#docker-compose-files).

## Wie die Images gebaut werden

Die Images `api`, `worker` und `mcp-server` verwenden `Dockerfile.prebuilt`, das ein Binary aus `target/release` auf dem Host (`APP_BIN`) in ein Laufzeit-Image (`RUNTIME_BASE`, aus `SYLVODE_RUNTIME_BASE`) kopiert. Das Laufzeit-Image muss eine glibc mitbringen, die mindestens so neu ist wie die des Hosts; auf Debian-Hosts wählt `scripts/start.sh` ein passendes `debian:<codename>-slim` und speichert es in `.env`.

Das Image `frontend` wird aus `frontend/Dockerfile` mit Bun im Build-Container gebaut und von nginx ausgeliefert. `SYLVODE_FRONTEND_DOCKERFILE=Dockerfile.prebuilt` liefert stattdessen ein vorhandenes `frontend/build` aus.

## Dienstarchitektur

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

Die Ports in den Kästen sind Container-Ports. Host-Ports werden auf `${SYLVODE_BIND_HOST:-127.0.0.1}` veröffentlicht; PostgreSQL wird nicht veröffentlicht.

## Dienste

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

Beim ersten Start mit leerem `pgdata`-Volume initialisiert das PostgreSQL-Image die Datenbank und führt die Dateien in `migrations/` aus. Die API wendet zudem beim Start jede fehlende Migration an.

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

Die erzeugte `config/sylvode.compose.toml` setzt `bind_addr = "0.0.0.0:8080"`, weil das nginx des Frontends an `api:8080` weiterleitet.

### worker

```yaml
worker:
  command: ["/app/worker", "--config", "/app/config/sylvode.toml"]
  volumes:
    - ${SYLVODE_APP_CONFIG_PATH:-./config/sylvode.compose.toml}:/app/config/sylvode.toml:ro
    - ./uploads:/app/uploads
```

Der Worker liest dieselbe Datei wie die API und veröffentlicht keinen Port.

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

Seine Datei enthält nur `[logging]` und `[mcp]`, mit `api_url = "http://api:8080"`. Jede HTTP-Anfrage muss das eigene Bot-Token des Aufrufers tragen; siehe [MCP-Server](../mcp-server/#authentication).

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

### webhook (optional)

Der Dienst `webhook` betreibt einen [Sylvode Webhook](/de/sylvode-webhook/)-Empfänger und startet nur mit dem Profil `connectors`:

```bash
docker compose --profile connectors up -d webhook
```

Er verwendet `${SYLVODE_WEBHOOK_IMAGE:-ghcr.io/openprx/openpr-webhook:latest}`, bindet `${SYLVODE_WEBHOOK_CONFIG:-./config/openpr-webhook.example.toml}` ein und veröffentlicht Port `9090`. Die Compose-Datei nennt noch das alte Image und führt die alte ausführbare Datei `/app/openpr-webhook` aus, die während der gesamten 1.x-Reihe funktioniert und eine Veraltungsmeldung auf stderr schreibt; setzen Sie `SYLVODE_WEBHOOK_IMAGE=ghcr.io/openprx/sylvode-webhook:latest`, um das Image unter seinem neuen Namen zu beziehen.

## Volumes

| Volume | Zweck |
|--------|---------|
| `pgdata` | PostgreSQL-Daten |
| `./uploads` | Hochgeladene Dateien (`[storage] dir = "/app/uploads"` in der erzeugten Datei) |
| `./migrations` | SQL-Migrationen für die erste Initialisierung der Datenbank |
| `./config/*.toml` | Konfigurationsdateien, schreibgeschützt eingebunden |

Die Container laufen als uid 1000; `scripts/start.sh` warnt, wenn `./uploads` oder die Konfigurationsdateien einer anderen uid gehören.

## Health-Checks

| Dienst | Prüfung | Intervall |
|---------|-------|----------|
| `postgres` | `pg_isready -U openpr -d openpr` | 5s |
| `api` | `curl -f http://localhost:8080/health` | 10s |
| `mcp-server` | `curl -f http://localhost:8090/health` | 10s |
| `frontend` | `wget --spider http://127.0.0.1/health` | 30s |

## Gängige Abläufe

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

`scripts/start.sh` führt `docker compose` aus; stellen Sie auf einem Podman-Host einen von Podman gestützten `docker`-Befehl und einen Compose-Provider bereit. Mit podman-compose baut `SYLVODE_COMPOSE_STAGED=1 bash scripts/start.sh` einmal und startet die Dienste in Abhängigkeitsreihenfolge. Das nginx des Frontends übernimmt seinen DNS-Resolver beim Start aus der `/etc/resolv.conf` des Containers, daher ist keine Podman-spezifische Resolver-Einstellung nötig. Unter rootless Podman korrigieren Sie den Besitz von `./uploads` mit `podman unshare chown -R 1000:1000 uploads`, wie es `scripts/start.sh` vorschlägt.

## Nächste Schritte

- [Produktionsbereitstellung](./production) -- Reverse-Proxy, HTTPS und Sicherheit
- [Konfiguration](../configuration/) -- Die Konfigurationsdatei und die Compose-Variablen
- [Fehlerbehebung](../troubleshooting/) -- Häufige Probleme
