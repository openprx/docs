# Быстрый старт

Это руководство настраивает Sylvode Webhook с одним агентом, пересылающим webhook, проверяет его на имитированных доставках, а затем направляет на него webhook Sylvode.

## Шаг 1: Создайте конфигурацию

Создайте файл `config.toml`:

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

Эта конфигурация:

- Прослушивает `127.0.0.1:9090` (используйте `0.0.0.0:9090`, если Sylvode работает на другом хосте или в контейнере)
- Требует подпись HMAC-SHA256, созданную с секретом `my-test-secret` (`allow_unsigned` по умолчанию равен `false`)
- Пересылает задачи для ботов на httpbin.org, который отвечает на каждый `POST` кодом `200 OK`

## Шаг 2: Запустите сервис

```bash
./target/release/sylvode-webhook config.toml
```

Вы должны увидеть (временные метки будут другими):

```
2026-10-05T14:43:30.862567Z  INFO sylvode_webhook::app: Loaded 1 agent(s)
2026-10-05T14:43:30.863988Z  INFO sylvode_webhook::app: tunnel subsystem disabled (feature flag or safe mode)
2026-10-05T14:43:30.866171Z  INFO sylvode_webhook::app: sylvode-webhook listening on 127.0.0.1:9090
```

## Шаг 3: Отправьте тестовое событие

Подпишите тестовую полезную нагрузку HMAC-SHA256 по точным байтам, которые вы отправляете, затем отправьте её:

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

Ответ (возвращается одной строкой; здесь отформатирован):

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

`result` — результат работы агента: для агента `webhook` это `webhook: <HTTP status of the target>` или `webhook_error: ...`, если запрос не удалось отправить. `route` показывает значения, которые сервис прочитал из полезной нагрузки для выбора агента.

Сервис записывает в лог:

```
INFO sylvode_webhook::handler: Received webhook event: issue.updated
INFO sylvode_webhook::handler: Dispatching to agent: Echo Agent (webhook)
```

## Шаг 4: Проверьте фильтрацию

События, не являющиеся задачами для ботов, подтверждаются и игнорируются:

```bash
PAYLOAD='{"event":"issue.created","data":{"issue":{"id":"1"}}}'
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

Ответ:

```json
{"reason":"not_bot_task","status":"ignored"}
```

## Шаг 5: Проверьте отклонение подписи

Недействительная подпись возвращает HTTP `401 Unauthorized` с пустым телом:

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

Запрос без заголовка подписи отклоняется так же, как и запрос, заголовки подписи которого противоречат друг другу.

## Шаг 6: Направьте Sylvode на сервис

В Sylvode создайте webhook рабочего пространства:

- **URL**: `http://<your-host>:9090/webhook`
- **Секрет**: явно задайте одно из значений из `webhook_secrets` (если секрет не указан, Sylvode генерирует случайный)
- **События**: любые из `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`
- **Пользователь-бот** (`bot_user_id`): пользователь-бот, от имени которого действует этот webhook

Sylvode API подписывает каждую доставку заголовком `X-Webhook-Signature: sha256=<hex>`, а также отправляет `X-Webhook-Event`, `X-Webhook-Delivery` и `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`. Он заполняет `bot_context` (с `is_bot_task = true`, id, именем и типом агента пользователя-бота и `trigger_reason`) только тогда, когда задача события назначена пользователю-боту webhook или, для `comment.created`, когда комментарий упоминает этого пользователя-бота. Все остальные доставки приходят с `bot_context: null` и здесь игнорируются. Повторных доставок нет.

Sylvode API отклоняет URL webhook, указывающие на частные или loopback-адреса, если хост не указан в его настройке `[outbound] allowed_hosts`.

## Как сопоставляются агенты

Для задачи бота сервис берёт **ключ бота** -- `bot_context.bot_name` или, если имени нет, `bot_context.bot_id` -- и выбирает первого подходящего агента в следующем порядке:

1. **По идентичности** -- агент, у которого `id` точно совпадает с ключом бота или `name` совпадает с ним без учёта регистра ASCII
2. **По типу** -- первый агент, у которого `agent_type` равен `bot_context.bot_agent_type`
3. **По маршруту** -- первый агент с таблицей `[agents.route]`, соответствующей событию

Агент с таблицей `[agents.route]` выбирается на любом из этих шагов, только если его ограничения маршрута совпадают. Если ни один агент не подходит, ответом будет `{"status":"no_agent","bot_key":"...","route":{...}}`. Подробности см. в разделе [Типы агентов](../agents/index.md#agent-matching-logic).

## Следующие шаги

- [Типы агентов](../agents/index.md) -- все 5 типов агентов
- [Справочник исполнителей](../agents/executors.md) -- подробно о каждом исполнителе
- [Справочник конфигурации](../configuration/index.md) -- полная схема TOML
