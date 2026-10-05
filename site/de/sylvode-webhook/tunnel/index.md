# WSS-Tunnel

Der WSS-Tunnel ist eine ausgehende WebSocket-Verbindung von Sylvode Webhook zu einem Control-Plane-Server. Statt auf eingehende HTTP-Webhooks zu warten, schickt die Control Plane Aufgaben über die dauerhafte Verbindung an den Dienst, und der Dienst führt sie mit einem `cli`-Agenten aus.

Das ist nützlich, wenn der Dienst hinter NAT oder einer Firewall läuft und keine eingehenden HTTP-Anfragen empfangen kann. Der Endpunkt `POST /webhook` funktioniert parallel zum Tunnel weiter.

## Funktionsweise

```
Control Plane (wss://...)
    ^         |
    |         | task.dispatch
    |         v
+-------------------+
| sylvode-webhook   |
|   tunnel client   |
|                   |
| task.ack  ------->|
| heartbeat ------->|
| task.result ----->|
+-------------------+
    |
    v
  CLI agent (codex / claude-code / opencode)
```

1. Sylvode Webhook öffnet eine WebSocket-Verbindung zur URL der Control Plane
2. Er authentifiziert sich mit `Authorization: Bearer <auth_token>` in der Upgrade-Anfrage
3. Er sendet alle `heartbeat_secs` einen Heartbeat-Umschlag
4. Er empfängt `task.dispatch`-Nachrichten von der Control Plane
5. Er bestätigt jede davon sofort mit `task.ack`
6. Er führt die Aufgabe asynchron mit einem `cli`-Agenten aus
7. Er sendet `task.result`, wenn der Lauf abgeschlossen ist

## Tunnel aktivieren

Der Tunnel erfordert **beides**:

1. Feature-Flag: `features.tunnel_enabled = true`
2. Tunnel-Abschnitt: `tunnel.enabled = true`

außerdem darf `SYLVODE_WEBHOOK_SAFE_MODE` (bzw. das alte `OPENPR_WEBHOOK_SAFE_MODE`) nicht eingeschaltet sein. Andernfalls zeigt das Start-Log `tunnel subsystem disabled (feature flag or safe mode)`.

`url`, `agent_id` und `auth_token` müssen ebenfalls gesetzt und nicht leer sein. Fehlt einer davon, protokolliert der Dienst beim Start einmal `tunnel enabled but url is missing` (bzw. `agent_id` / `auth_token`) und läuft ohne Tunnel; er versucht es nicht erneut.

```toml
[features]
tunnel_enabled = true
cli_enabled = true  # Required: tasks are run by a cli agent

[tunnel]
enabled = true
url = "wss://control.example.com/ws/agent"
agent_id = "my-webhook-agent"
auth_token = "your-bearer-token"
reconnect_secs = 3
heartbeat_secs = 20

[[agents]]
id = "coder"
name = "Code Agent"
agent_type = "cli"

[agents.cli]
executor = "codex"
workdir = "/opt/projects/backend"
prompt_template = "Fix issue {issue_id}: {title}\nContext: {reason}"
```

## Format des Nachrichtenumschlags

Alle Tunnel-Nachrichten sind JSON-Textframes mit diesem Umschlag:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "type": "heartbeat",
  "ts": 1711234567,
  "agent_id": "my-webhook-agent",
  "payload": { "alive": true },
  "sig": "sha256=abc123..."
}
```

| Feld | Typ | Beschreibung |
|-------|------|-------------|
| `id` | String (UUID v4 bei ausgehenden Nachrichten) | Nachrichtenbezeichner |
| `type` | String | Nachrichtentyp (siehe unten) |
| `ts` | Integer | Unix-Zeitstempel (Sekunden) |
| `agent_id` | String | `tunnel.agent_id` bei ausgehenden Nachrichten |
| `payload` | Beliebiges JSON | Typspezifischer Payload |
| `sig` | String (optional) | `sha256=<hex>`-HMAC-SHA256 des Umschlags; fehlt, wenn nicht signiert |

## Nachrichtentypen

### Ausgehend (Dienst an Control Plane)

| Typ | Wann | Payload |
|------|------|---------|
| `heartbeat` | Alle `heartbeat_secs` | `{"alive": true}` |
| `task.ack` | Sofort beim Empfang einer Aufgabe | `{"run_id": "...", "issue_id": "...", "status": "accepted"}` |
| `task.result` | Nach Abschluss der Aufgabe | `{"run_id": "...", "issue_id": "...", "status": "...", "summary": "..."}` |
| `error` | Bei einer abgelehnten eingehenden Nachricht | `{"reason": "invalid_json"}` oder `{"reason": "missing_signature" or "bad_signature", "msg_id": "..."}` |

`task.result` meldet den `status` `success`, `failed` oder `timeout`. Die `summary` lautet `cli execution completed` bei Erfolg, sonst `cli execution failed` / `cli execution timeout`, `cli disabled by feature flag or safe mode`, wenn `cli_enabled` ausgeschaltet ist, oder `no cli agent configured`, wenn kein geeigneter Agent existiert. In `task.ack` und in einem Ergebnis `no cli agent configured` ist `issue_id` die `issue_id` der Zuweisung (oder die in `body` gefundene) und kann `null` sein; in jedem anderen `task.result` ist es die im Aufgaben-Body gefundene Issue-ID oder `unknown`.

### Eingehend (Control Plane an Dienst)

| Typ | Zweck | Payload |
|------|---------|---------|
| `task.dispatch` | Diesem Dienst eine Aufgabe zuweisen | `{"run_id": "...", "issue_id": "...", "agent": "...", "body": {...}}` |

Eingehende Nachrichten jedes anderen Typs sowie Nicht-Text-Frames werden ignoriert.

## Ablauf der Aufgabenzuweisung

```
Control Plane                   sylvode-webhook
    |                                 |
    |--- task.dispatch ------------->|
    |<--- task.ack (immediate) ------|
    |                                 |
    |                                 |--- run cli agent
    |                                 |    (async, up to timeout_secs)
    |                                 |
    |<--- task.result ---------------|
    |                                 |
```

Die Felder des `task.dispatch`-Payloads (alle optional):

| Feld | Typ | Beschreibung |
|-------|------|-------------|
| `run_id` | String | Laufbezeichner; fehlt er, wird `run-<uuid>` erzeugt |
| `issue_id` | String | Issue-ID, die in `task.ack` zurückgegeben wird; fehlt sie, wird sie wie der Platzhalter `{issue_id}` aus `body` gelesen. Der Lauf selbst (Prompt, Callbacks, `task.result`) liest die Issue-ID immer aus dem Body |
| `agent` | String | ID des zu verwendenden `cli`-Agenten. Fehlt sie, wird der erste `cli`-Agent verwendet; ist sie gesetzt, aber kein `cli`-Agent hat diese ID, schlägt die Aufgabe mit `no cli agent configured` fehl |
| `body` | Object | Payload, der dem Agenten zum Aufbau des Prompts übergeben wird; fehlt er, wird der gesamte `payload` verwendet |

Der Lauf folgt den Regeln des [cli-Executors](../agents/executors.md#cli), mit einem Unterschied: Sind Callbacks aktiviert, wird bei jedem Ergebnis ein Ergebnis-Callback gesendet.

## HMAC-Signierung der Umschläge

Ist `tunnel.hmac_secret` konfiguriert, wird jeder ausgehende Umschlag signiert:

1. Der Umschlag wird ohne das Feld `sig` zu JSON serialisiert
2. Über diese Bytes wird mit dem Geheimnis ein HMAC-SHA256 berechnet
3. Die Signatur wird als `sha256=<hex>` in das Feld `sig` geschrieben

Eingehende Nachrichten werden in dieser Reihenfolge geprüft:

- `require_inbound_sig = true` und kein `sig`: abgelehnt mit einem `error`-Umschlag (`missing_signature`)
- `hmac_secret` gesetzt und `sig` fehlt oder passt nicht: abgelehnt mit einem `error`-Umschlag (`bad_signature`)
- `hmac_secret` nicht gesetzt: `sig` wird nicht geprüft

`hmac_secret` allein verlangt also bereits eine gültige Signatur bei jeder eingehenden Nachricht; `require_inbound_sig` ohne `hmac_secret` verlangt nur, dass ein Feld `sig` vorhanden ist.

```toml
[tunnel]
hmac_secret = "shared-secret-with-control-plane"
require_inbound_sig = true
```

## Verhalten bei Neuverbindung

Der Tunnel-Client verbindet sich automatisch neu:

- Anfängliche Wartezeit: `reconnect_secs` (Standard: 3 Sekunden; mindestens 1 wird verwendet)
- Backoff: verdoppelt sich nach jedem Versuch
- Maximaler Backoff: `runtime.tunnel_reconnect_backoff_max_secs` (Standard: 60 Sekunden; nie unter `reconnect_secs`)
- Wird nach einer erfolgreichen Verbindung auf die Basiswartezeit zurückgesetzt

Eine URL, die nicht mit `ws://` oder `wss://` beginnt, wird als Fehler protokolliert und nach demselben Zeitplan erneut versucht.

## Steuerung der Nebenläufigkeit

Über den Tunnel gestartete CLI-Läufe werden durch `runtime.cli_max_concurrency` begrenzt:

```toml
[runtime]
cli_max_concurrency = 2  # Allow 2 concurrent CLI tasks (default: 1)
```

Aufgaben über dem Limit warten auf einen freien Platz; ihr `task.ack` wird trotzdem sofort gesendet. Das Limit gilt nicht für `cli`-Aufgaben, die über `POST /webhook` eintreffen.

## Konfigurationsreferenz

| Feld | Standard | Beschreibung |
|-------|---------|-------------|
| `tunnel.enabled` | `false` | Tunnel aktivieren/deaktivieren |
| `tunnel.url` | -- | WebSocket-URL (`wss://` oder `ws://`); erforderlich |
| `tunnel.agent_id` | -- | Bezeichner, den die Control Plane für diesen Dienst registriert hat; erforderlich, kein Standard |
| `tunnel.auth_token` | -- | Bearer-Token zur Authentifizierung; erforderlich |
| `tunnel.reconnect_secs` | `3` | Basisintervall für Neuverbindungen (mindestens 1 wird verwendet) |
| `tunnel.heartbeat_secs` | `20` | Heartbeat-Intervall (mindestens 3 wird verwendet) |
| `tunnel.hmac_secret` | -- | HMAC-SHA256-Geheimnis zum Signieren und Prüfen von Umschlägen |
| `tunnel.require_inbound_sig` | `false` | Eingehende Nachrichten ohne `sig` ablehnen |

## Sicherheitshinweise

- Verwenden Sie in der Produktion immer `wss://`. Der Dienst protokolliert bei jedem Verbindungsversuch über `ws://` die Meldung `tunnel using insecure ws:// transport; prefer wss:// in production`.
- Das `auth_token` wird während des WebSocket-Upgrades als HTTP-Header gesendet; verwenden Sie TLS.
- Setzen Sie `hmac_secret`, um gefälschte Aufgabenzuweisungen zu verhindern.
