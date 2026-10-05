# WSS-туннель

WSS-туннель — это исходящее WebSocket-соединение от Sylvode Webhook к серверу плоскости управления. Вместо ожидания входящих HTTP-webhook плоскость управления передаёт задачи сервису по постоянному соединению, а сервис выполняет их с помощью агента `cli`.

Это полезно, когда сервис работает за NAT или межсетевым экраном и не может принимать входящие HTTP-запросы. Эндпоинт `POST /webhook` продолжает работать параллельно с туннелем.

## Как это работает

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

1. Sylvode Webhook открывает WebSocket-соединение с URL плоскости управления
2. Он аутентифицируется с помощью `Authorization: Bearer <auth_token>` в запросе на upgrade
3. Он отправляет конверт heartbeat каждые `heartbeat_secs`
4. Он получает сообщения `task.dispatch` от плоскости управления
5. Он сразу подтверждает каждое из них сообщением `task.ack`
6. Он асинхронно выполняет задачу с помощью агента `cli`
7. Он отправляет `task.result`, когда выполнение завершается

## Включение туннеля

Для туннеля требуются **оба** условия:

1. Флаг функции: `features.tunnel_enabled = true`
2. Раздел туннеля: `tunnel.enabled = true`

а `SYLVODE_WEBHOOK_SAFE_MODE` (или устаревший `OPENPR_WEBHOOK_SAFE_MODE`) не должен быть включён. Иначе в логе запуска появляется `tunnel subsystem disabled (feature flag or safe mode)`.

`url`, `agent_id` и `auth_token` также должны быть заданы и непусты. Если одного из них нет, сервис один раз при запуске записывает в лог `tunnel enabled but url is missing` (или `agent_id` / `auth_token`) и работает без туннеля; повторных попыток нет.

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

## Формат конверта сообщения

Все сообщения туннеля — текстовые JSON-фреймы с таким конвертом:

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

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | String (UUID v4 для исходящих сообщений) | Идентификатор сообщения |
| `type` | String | Тип сообщения (см. ниже) |
| `ts` | Integer | Временная метка Unix (секунды) |
| `agent_id` | String | `tunnel.agent_id` для исходящих сообщений |
| `payload` | Любой JSON | Полезная нагрузка, зависящая от типа |
| `sig` | String (необязательно) | `sha256=<hex>` — HMAC-SHA256 конверта; отсутствует, если конверт не подписан |

## Типы сообщений

### Исходящие (от сервиса к плоскости управления)

| Тип | Когда | Полезная нагрузка |
|-----|-------|-------------------|
| `heartbeat` | Каждые `heartbeat_secs` | `{"alive": true}` |
| `task.ack` | Сразу после получения задачи | `{"run_id": "...", "issue_id": "...", "status": "accepted"}` |
| `task.result` | После завершения задачи | `{"run_id": "...", "issue_id": "...", "status": "...", "summary": "..."}` |
| `error` | При отклонении входящего сообщения | `{"reason": "invalid_json"}` или `{"reason": "missing_signature" or "bad_signature", "msg_id": "..."}` |

`task.result` сообщает `status` `success`, `failed` или `timeout`. `summary` равен `cli execution completed` при успехе, `cli execution failed` / `cli execution timeout` в остальных случаях, `cli disabled by feature flag or safe mode`, когда `cli_enabled` выключен, или `no cli agent configured`, когда подходящего агента нет. В `task.ack` и в результате `no cli agent configured` `issue_id` — это `issue_id` из dispatch (или найденный в `body`) и может быть `null`; во всех остальных `task.result` это id задачи, найденный в теле задачи, или `unknown`.

### Входящие (от плоскости управления к сервису)

| Тип | Назначение | Полезная нагрузка |
|-----|------------|-------------------|
| `task.dispatch` | Назначить задачу этому сервису | `{"run_id": "...", "issue_id": "...", "agent": "...", "body": {...}}` |

Входящие сообщения любого другого типа, а также нетекстовые фреймы игнорируются.

## Поток диспетчеризации задачи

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

Поля полезной нагрузки `task.dispatch` (все необязательные):

| Поле | Тип | Описание |
|------|-----|----------|
| `run_id` | String | Идентификатор запуска; если отсутствует, генерируется `run-<uuid>` |
| `issue_id` | String | ID задачи, возвращаемый в `task.ack`; если отсутствует, он читается из `body` так же, как плейсхолдер `{issue_id}`. Сам запуск (промпт, обратные вызовы, `task.result`) всегда читает id задачи из тела |
| `agent` | String | ID используемого агента `cli`. Если отсутствует, используется первый агент `cli`; если задан, но агента `cli` с таким ID нет, задача завершается с `no cli agent configured` |
| `body` | Object | Полезная нагрузка, передаваемая агенту для построения промпта; если отсутствует, используется весь `payload` |

Запуск следует правилам [исполнителя cli](../agents/executors.md#cli) с одним отличием: когда обратные вызовы включены, вызов с результатом отправляется при любом исходе.

## Подпись конвертов HMAC

Когда настроен `tunnel.hmac_secret`, каждый исходящий конверт подписывается:

1. Конверт сериализуется в JSON без поля `sig`
2. По этим байтам вычисляется HMAC-SHA256 с использованием секрета
3. Подпись записывается в поле `sig` в виде `sha256=<hex>`

Входящие сообщения проверяются в следующем порядке:

- `require_inbound_sig = true` и `sig` отсутствует: отклоняется с конвертом `error` (`missing_signature`)
- `hmac_secret` задан, а `sig` отсутствует или не совпадает: отклоняется с конвертом `error` (`bad_signature`)
- `hmac_secret` не задан: `sig` не проверяется

Таким образом, один лишь `hmac_secret` уже требует действительной подписи у каждого входящего сообщения; `require_inbound_sig` без `hmac_secret` требует только наличия поля `sig`.

```toml
[tunnel]
hmac_secret = "shared-secret-with-control-plane"
require_inbound_sig = true
```

## Поведение при переподключении

Клиент туннеля переподключается автоматически:

- Начальная задержка повтора: `reconnect_secs` (по умолчанию 3 секунды; используется не менее 1)
- Отсрочка: удваивается после каждой попытки
- Максимальная отсрочка: `runtime.tunnel_reconnect_backoff_max_secs` (по умолчанию 60 секунд; никогда не меньше `reconnect_secs`)
- После успешного подключения сбрасывается до базовой задержки

URL, который не начинается с `ws://` или `wss://`, записывается в лог как ошибка, и попытки повторяются по тому же расписанию.

## Управление параллелизмом

Запуски CLI, начатые через туннель, ограничены параметром `runtime.cli_max_concurrency`:

```toml
[runtime]
cli_max_concurrency = 2  # Allow 2 concurrent CLI tasks (default: 1)
```

Задачи сверх лимита ждут освобождения слота; их `task.ack` всё равно отправляется сразу. Лимит не применяется к задачам `cli`, поступающим через `POST /webhook`.

## Справочник конфигурации

| Поле | По умолчанию | Описание |
|------|--------------|----------|
| `tunnel.enabled` | `false` | Включить/отключить туннель |
| `tunnel.url` | -- | URL WebSocket (`wss://` или `ws://`); обязателен |
| `tunnel.agent_id` | -- | Идентификатор, зарегистрированный плоскостью управления для этого сервиса; обязателен, значения по умолчанию нет |
| `tunnel.auth_token` | -- | Bearer-токен для аутентификации; обязателен |
| `tunnel.reconnect_secs` | `3` | Базовый интервал переподключения (используется не менее 1) |
| `tunnel.heartbeat_secs` | `20` | Интервал heartbeat (используется не менее 3) |
| `tunnel.hmac_secret` | -- | Секрет HMAC-SHA256 для подписи и проверки конвертов |
| `tunnel.require_inbound_sig` | `false` | Отклонять входящие сообщения без `sig` |

## Замечания по безопасности

- В продакшене всегда используйте `wss://`. При каждой попытке подключения через `ws://` сервис записывает в лог `tunnel using insecure ws:// transport; prefer wss:// in production`.
- `auth_token` передаётся как HTTP-заголовок во время WebSocket upgrade; используйте TLS.
- Задайте `hmac_secret`, чтобы предотвратить подделку диспетчеризации задач.
