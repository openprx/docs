# Schnellstart

Diese Anleitung richtet Sylvode Webhook mit einem einzelnen Agenten zur Webhook-Weiterleitung ein, testet ihn mit simulierten Zustellungen und lässt anschließend einen Sylvode-Webhook auf ihn zeigen.

## Schritt 1: Konfiguration anlegen

Legen Sie eine Datei namens `config.toml` an:

```toml
[server]
listen = "127.0.0.1:9090"

[security]
webhook_secrets = ["my-test-secret"]

[[agents]]
id = "echo-agent"
name = "Echo Agent"
agent_type = "webhook"

[agents.webhook]
url = "https://httpbin.org/post"
```

Diese Konfiguration:

- Lauscht auf `127.0.0.1:9090` (verwenden Sie `0.0.0.0:9090`, wenn Sylvode auf einem anderen Host oder in einem Container läuft)
- Verlangt eine HMAC-SHA256-Signatur, die mit dem Geheimnis `my-test-secret` erstellt wurde (`allow_unsigned` ist standardmäßig `false`)
- Leitet Bot-Aufgaben an httpbin.org weiter, das jeden `POST` mit `200 OK` beantwortet

## Schritt 2: Dienst starten

```bash
./target/release/sylvode-webhook config.toml
```

Sie sollten Folgendes sehen (die Zeitstempel weichen ab):

```
2026-10-05T14:43:30.862567Z  INFO sylvode_webhook::app: Loaded 1 agent(s)
2026-10-05T14:43:30.863988Z  INFO sylvode_webhook::app: tunnel subsystem disabled (feature flag or safe mode)
2026-10-05T14:43:30.866171Z  INFO sylvode_webhook::app: sylvode-webhook listening on 127.0.0.1:9090
```

## Schritt 3: Testereignis senden

Signieren Sie einen Test-Payload mit HMAC-SHA256 über exakt die Bytes, die Sie senden, und posten Sie ihn dann:

```bash
# The test payload
PAYLOAD='{"event":"issue.updated","bot_context":{"is_bot_task":true,"bot_name":"echo-agent","bot_agent_type":"webhook"},"data":{"issue":{"id":"42","key":"PROJ-42","title":"Fix login bug"}},"actor":{"name":"alice"},"project":{"name":"backend"}}'

# Compute the HMAC-SHA256 signature (hex)
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

# Send the webhook
curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

Antwort (wird in einer Zeile zurückgegeben; hier formatiert):

```json
{
  "agent": "echo-agent",
  "result": "webhook: 200 OK",
  "route": {
    "agent_type": "webhook",
    "bot_id": null,
    "bot_key": "echo-agent",
    "bot_name": "echo-agent",
    "event": "issue.updated",
    "form_key": null,
    "project_type": null,
    "trigger_kind": null
  },
  "status": "dispatched"
}
```

`result` ist das Ergebnis des Agenten: bei einem `webhook`-Agenten `webhook: <HTTP status of the target>` bzw. `webhook_error: ...`, wenn die Anfrage nicht gesendet werden konnte. `route` zeigt die Werte, die der Dienst aus dem Payload gelesen hat, um den Agenten auszuwählen.

Der Dienst protokolliert:

```
INFO sylvode_webhook::handler: Received webhook event: issue.updated
INFO sylvode_webhook::handler: Dispatching to agent: Echo Agent (webhook)
```

## Schritt 4: Filterung testen

Ereignisse, die keine Bot-Aufgaben sind, werden quittiert und ignoriert:

```bash
PAYLOAD='{"event":"issue.created","data":{"issue":{"id":"1"}}}'
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

Antwort:

```json
{"reason":"not_bot_task","status":"ignored"}
```

## Schritt 5: Ablehnung der Signatur testen

Eine ungültige Signatur liefert HTTP `401 Unauthorized` mit leerem Body:

```bash
curl -i -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=invalid" \
  -d '{"event":"test"}'
```

```
HTTP/1.1 401 Unauthorized
content-length: 0
```

Ein fehlender Signatur-Header wird genauso abgelehnt, ebenso eine Anfrage, deren Signatur-Header einander widersprechen.

## Schritt 6: Sylvode auf den Dienst ausrichten

Legen Sie in Sylvode einen Arbeitsbereichs-Webhook an:

- **URL**: `http://<your-host>:9090/webhook`
- **Geheimnis**: setzen Sie es ausdrücklich auf einen der Werte in `webhook_secrets` (Sylvode erzeugt ein zufälliges Geheimnis, wenn keines angegeben ist)
- **Ereignisse**: beliebige aus `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`
- **Bot-Benutzer** (`bot_user_id`): der Bot-Benutzer, für den dieser Webhook handelt

Die Sylvode-API signiert jede Zustellung mit `X-Webhook-Signature: sha256=<hex>` und sendet außerdem `X-Webhook-Event`, `X-Webhook-Delivery` und `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`. Sie füllt `bot_context` (mit `is_bot_task = true`, ID, Name und Agententyp des Bot-Benutzers sowie einem `trigger_reason`) nur dann, wenn das Issue des Ereignisses dem Bot-Benutzer des Webhooks zugewiesen ist oder, bei `comment.created`, wenn der Kommentar diesen Bot-Benutzer erwähnt. Alle anderen Zustellungen kommen mit `bot_context: null` an und werden hier ignoriert. Zustellungen werden nicht wiederholt.

Die Sylvode-API lehnt Webhook-URLs ab, die auf private oder Loopback-Adressen zeigen, sofern der Host nicht in ihrer Einstellung `[outbound] allowed_hosts` aufgeführt ist.

## Agentenzuordnung verstehen

Für eine Bot-Aufgabe nimmt der Dienst den **Bot-Schlüssel** -- `bot_context.bot_name` oder `bot_context.bot_id`, wenn kein Name vorhanden ist -- und wählt den ersten passenden Agenten in dieser Reihenfolge:

1. **Nach Identität** -- ein Agent, dessen `id` exakt dem Bot-Schlüssel entspricht oder dessen `name` ihm ohne Beachtung der ASCII-Groß-/Kleinschreibung entspricht
2. **Nach Typ** -- der erste Agent, dessen `agent_type` gleich `bot_context.bot_agent_type` ist
3. **Nach Route** -- der erste Agent mit einer `[agents.route]`-Tabelle, die zum Ereignis passt

Ein Agent mit einer `[agents.route]`-Tabelle wird in jedem dieser Schritte nur gewählt, wenn seine Routing-Einschränkungen passen. Passt kein Agent, lautet die Antwort `{"status":"no_agent","bot_key":"...","route":{...}}`. Einzelheiten finden Sie unter [Agententypen](../agents/index.md#agent-matching-logic).

## Nächste Schritte

- [Agententypen](../agents/index.md) -- lernen Sie alle 5 Agententypen kennen
- [Executor-Referenz](../agents/executors.md) -- ausführliche Beschreibung jedes Executors
- [Konfigurationsreferenz](../configuration/index.md) -- vollständiges TOML-Schema
