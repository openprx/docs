# Túnel WSS

El túnel WSS es una conexión WebSocket saliente desde Sylvode Webhook hacia un servidor del plano de control. En lugar de esperar webhooks HTTP entrantes, el plano de control envía tareas al servicio a través de la conexión persistente, y el servicio las ejecuta con un agente `cli`.

Esto resulta útil cuando el servicio se ejecuta detrás de un NAT o un firewall y no puede recibir peticiones HTTP entrantes. El endpoint `POST /webhook` sigue funcionando junto al túnel.

## Cómo Funciona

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

1. Sylvode Webhook abre una conexión WebSocket con la URL del plano de control
2. Se autentica con `Authorization: Bearer <auth_token>` en la petición de upgrade
3. Envía un sobre de heartbeat cada `heartbeat_secs`
4. Recibe mensajes `task.dispatch` del plano de control
5. Confirma cada uno de inmediato con `task.ack`
6. Ejecuta la tarea de forma asíncrona con un agente `cli`
7. Envía `task.result` cuando la ejecución termina

## Activar el Túnel

El túnel requiere **ambas** cosas:

1. Feature flag: `features.tunnel_enabled = true`
2. Sección del túnel: `tunnel.enabled = true`

y además `SYLVODE_WEBHOOK_SAFE_MODE` (o la heredada `OPENPR_WEBHOOK_SAFE_MODE`) no debe estar activa. De lo contrario, el log de arranque muestra `tunnel subsystem disabled (feature flag or safe mode)`.

`url`, `agent_id` y `auth_token` también deben estar definidos y no vacíos. Si falta alguno, el servicio registra `tunnel enabled but url is missing` (o `agent_id` / `auth_token`) una vez al arrancar y funciona sin el túnel; no lo reintenta.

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

## Formato del Sobre de Mensaje

Todos los mensajes del túnel son frames de texto JSON con este sobre:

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

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | String (UUID v4 para los mensajes salientes) | Identificador del mensaje |
| `type` | String | Tipo de mensaje (ver más abajo) |
| `ts` | Integer | Marca de tiempo Unix (segundos) |
| `agent_id` | String | `tunnel.agent_id` para los mensajes salientes |
| `payload` | Cualquier JSON | Payload específico del tipo |
| `sig` | String (opcional) | HMAC-SHA256 del sobre en formato `sha256=<hex>`; se omite cuando no está firmado |

## Tipos de Mensaje

### Salientes (del servicio al plano de control)

| Tipo | Cuándo | Payload |
|------|--------|---------|
| `heartbeat` | Cada `heartbeat_secs` | `{"alive": true}` |
| `task.ack` | Inmediatamente al recibir una tarea | `{"run_id": "...", "issue_id": "...", "status": "accepted"}` |
| `task.result` | Cuando la tarea termina | `{"run_id": "...", "issue_id": "...", "status": "...", "summary": "..."}` |
| `error` | Ante un mensaje entrante rechazado | `{"reason": "invalid_json"}`, o `{"reason": "missing_signature" or "bad_signature", "msg_id": "..."}` |

`task.result` informa `status` `success`, `failed` o `timeout`. El `summary` es `cli execution completed` en caso de éxito, `cli execution failed` / `cli execution timeout` en caso contrario, `cli disabled by feature flag or safe mode` cuando `cli_enabled` está desactivado, o `no cli agent configured` cuando no existe ningún agente adecuado. En `task.ack` y en un resultado `no cli agent configured`, `issue_id` es el `issue_id` del despacho (o el que se encuentre en `body`) y puede ser `null`; en cualquier otro `task.result` es el id de incidencia encontrado en el cuerpo de la tarea, o `unknown`.

### Entrantes (del plano de control al servicio)

| Tipo | Propósito | Payload |
|------|-----------|---------|
| `task.dispatch` | Asignar una tarea a este servicio | `{"run_id": "...", "issue_id": "...", "agent": "...", "body": {...}}` |

Los mensajes entrantes de cualquier otro tipo, y los frames que no son de texto, se ignoran.

## Flujo de Despacho de Tareas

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

Los campos del payload de `task.dispatch` (todos opcionales):

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `run_id` | String | Identificador de la ejecución; si falta, se genera `run-<uuid>` |
| `issue_id` | String | ID de la incidencia que se devuelve en `task.ack`; si falta, se lee de `body` igual que el marcador `{issue_id}`. La ejecución en sí (prompt, callbacks, `task.result`) siempre lee el id de la incidencia del cuerpo |
| `agent` | String | ID del agente `cli` que se usará. Si falta, se usa el primer agente `cli`; si está definido pero ningún agente `cli` tiene ese ID, la tarea falla con `no cli agent configured` |
| `body` | Object | Payload que se entrega al agente para construir el prompt; si falta, se usa el `payload` completo |

La ejecución sigue las reglas del [executor cli](../agents/executors.md#cli), con una diferencia: cuando los callbacks están activados, se envía un callback de resultado en todos los casos.

## Firma HMAC de Sobres

Cuando `tunnel.hmac_secret` está configurado, cada sobre saliente se firma:

1. El sobre se serializa a JSON sin el campo `sig`
2. Se calcula un HMAC-SHA256 sobre esos bytes usando el secreto
3. La firma se coloca como `sha256=<hex>` en el campo `sig`

Los mensajes entrantes se comprueban en este orden:

- `require_inbound_sig = true` y sin `sig`: se rechaza con un sobre `error` (`missing_signature`)
- `hmac_secret` definido y `sig` ausente o que no coincide: se rechaza con un sobre `error` (`bad_signature`)
- `hmac_secret` no definido: `sig` no se verifica

Por tanto, `hmac_secret` por sí solo ya exige una firma válida en cada mensaje entrante; `require_inbound_sig` sin `hmac_secret` solo exige que haya un campo `sig`.

```toml
[tunnel]
hmac_secret = "shared-secret-with-control-plane"
require_inbound_sig = true
```

## Comportamiento de Reconexión

El cliente del túnel se reconecta automáticamente:

- Retardo inicial de reintento: `reconnect_secs` (por defecto: 3 segundos; se usa como mínimo 1)
- Backoff: se duplica tras cada intento
- Backoff máximo: `runtime.tunnel_reconnect_backoff_max_secs` (por defecto: 60 segundos; nunca inferior a `reconnect_secs`)
- Vuelve al retardo base tras una conexión correcta

Una URL que no empieza por `ws://` o `wss://` se registra como error y se reintenta con la misma cadencia.

## Control de Concurrencia

Las ejecuciones CLI iniciadas a través del túnel están limitadas por `runtime.cli_max_concurrency`:

```toml
[runtime]
cli_max_concurrency = 2  # Allow 2 concurrent CLI tasks (default: 1)
```

Las tareas que superan el límite esperan a que haya un hueco libre; su `task.ack` se sigue enviando de inmediato. El límite no se aplica a las tareas `cli` que llegan por `POST /webhook`.

## Referencia de Configuración

| Campo | Por defecto | Descripción |
|-------|-------------|-------------|
| `tunnel.enabled` | `false` | Activa o desactiva el túnel |
| `tunnel.url` | -- | URL WebSocket (`wss://` o `ws://`); obligatorio |
| `tunnel.agent_id` | -- | Identificador que el plano de control registró para este servicio; obligatorio, sin valor por defecto |
| `tunnel.auth_token` | -- | Token Bearer para la autenticación; obligatorio |
| `tunnel.reconnect_secs` | `3` | Intervalo base de reconexión (se usa como mínimo 1) |
| `tunnel.heartbeat_secs` | `20` | Intervalo de heartbeat (se usa como mínimo 3) |
| `tunnel.hmac_secret` | -- | Secreto HMAC-SHA256 para firmar y verificar sobres |
| `tunnel.require_inbound_sig` | `false` | Rechaza los mensajes entrantes sin `sig` |

## Notas de Seguridad

- Usa siempre `wss://` en producción. El servicio registra `tunnel using insecure ws:// transport; prefer wss:// in production` en cada intento de conexión por `ws://`.
- El `auth_token` se envía como cabecera HTTP durante el upgrade de WebSocket; usa TLS.
- Define `hmac_secret` para evitar despachos de tareas suplantados.
