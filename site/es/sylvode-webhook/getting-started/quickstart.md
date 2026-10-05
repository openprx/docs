# Inicio Rápido

Esta guía configura Sylvode Webhook con un único agente de reenvío de webhook, lo prueba con entregas simuladas y después apunta un webhook de Sylvode hacia él.

## Paso 1: Crear la Configuración

Crea un archivo llamado `config.toml`:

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

Esta configuración:

- Escucha en `127.0.0.1:9090` (usa `0.0.0.0:9090` cuando Sylvode se ejecute en otro host o en un contenedor)
- Exige una firma HMAC-SHA256 generada con el secreto `my-test-secret` (`allow_unsigned` vale `false` por defecto)
- Reenvía las tareas de bot a httpbin.org, que responde a cada `POST` con `200 OK`

## Paso 2: Iniciar el Servicio

```bash
./target/release/sylvode-webhook config.toml
```

Deberías ver (las marcas de tiempo serán distintas):

```
2026-10-05T14:43:30.862567Z  INFO sylvode_webhook::app: Loaded 1 agent(s)
2026-10-05T14:43:30.863988Z  INFO sylvode_webhook::app: tunnel subsystem disabled (feature flag or safe mode)
2026-10-05T14:43:30.866171Z  INFO sylvode_webhook::app: sylvode-webhook listening on 127.0.0.1:9090
```

## Paso 3: Enviar un Evento de Prueba

Firma un payload de prueba con HMAC-SHA256 sobre exactamente los bytes que envías y luego publícalo:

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

Respuesta (se devuelve en una sola línea; aquí se muestra formateada):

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

`result` es el resultado del agente: para un agente `webhook`, `webhook: <HTTP status of the target>`, o `webhook_error: ...` cuando no se pudo enviar la petición. `route` muestra los valores que el servicio leyó del payload para elegir el agente.

El servicio registra:

```
INFO sylvode_webhook::handler: Received webhook event: issue.updated
INFO sylvode_webhook::handler: Dispatching to agent: Echo Agent (webhook)
```

## Paso 4: Probar el Filtrado

Los eventos que no son tareas de bot se confirman y se ignoran:

```bash
PAYLOAD='{"event":"issue.created","data":{"issue":{"id":"1"}}}'
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

Respuesta:

```json
{"reason":"not_bot_task","status":"ignored"}
```

## Paso 5: Probar el Rechazo de Firmas

Una firma no válida devuelve HTTP `401 Unauthorized` con el cuerpo vacío:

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

Una petición sin cabecera de firma se rechaza del mismo modo, igual que una petición cuyas cabeceras de firma no coinciden entre sí.

## Paso 6: Apuntar Sylvode al Servicio

En Sylvode, crea un webhook del espacio de trabajo:

- **URL**: `http://<your-host>:9090/webhook`
- **Secreto**: establécelo explícitamente a uno de los valores de `webhook_secrets` (Sylvode genera un secreto aleatorio si no se indica ninguno)
- **Eventos**: cualquiera de `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`
- **Usuario bot** (`bot_user_id`): el usuario bot en cuyo nombre actúa este webhook

La API de Sylvode firma cada entrega con `X-Webhook-Signature: sha256=<hex>` y envía además `X-Webhook-Event`, `X-Webhook-Delivery` y `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`. Rellena `bot_context` (con `is_bot_task = true`, el id, el nombre y el tipo de agente del usuario bot, y un `trigger_reason`) solo cuando la incidencia del evento está asignada al usuario bot del webhook o, en el caso de `comment.created`, cuando el comentario menciona a ese usuario bot. Todas las demás entregas llegan con `bot_context: null` y aquí se ignoran. Las entregas no se reintentan.

La API de Sylvode rechaza las URL de webhook que apuntan a direcciones privadas o de loopback, salvo que el host figure en su ajuste `[outbound] allowed_hosts`.

## Cómo Funciona la Selección de Agentes

Para una tarea de bot, el servicio toma la **clave del bot** -- `bot_context.bot_name`, o `bot_context.bot_id` cuando no hay nombre -- y elige el primer agente que coincida, en este orden:

1. **Por identidad** -- un agente cuyo `id` sea exactamente igual a la clave del bot, o cuyo `name` sea igual a ella sin distinguir mayúsculas y minúsculas ASCII
2. **Por tipo** -- el primer agente cuyo `agent_type` sea igual a `bot_context.bot_agent_type`
3. **Por ruta** -- el primer agente que tenga una tabla `[agents.route]` que coincida con el evento

Un agente con una tabla `[agents.route]` solo se elige en cualquiera de estos pasos cuando sus restricciones de ruta coinciden. Si ningún agente coincide, la respuesta es `{"status":"no_agent","bot_key":"...","route":{...}}`. Consulta [Tipos de Agentes](../agents/index.md#agent-matching-logic) para más detalles.

## Próximos Pasos

- [Tipos de Agentes](../agents/index.md) -- conoce los 5 tipos de agente
- [Referencia de Ejecutores](../agents/executors.md) -- análisis en profundidad de cada ejecutor
- [Referencia de Configuración](../configuration/index.md) -- esquema TOML completo
