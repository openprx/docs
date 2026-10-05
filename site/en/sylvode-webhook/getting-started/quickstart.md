# Quick Start

This guide sets up Sylvode Webhook with a single webhook-forwarding agent, tests it with simulated deliveries, and then points a Sylvode webhook at it.

## Step 1: Create the Configuration

Create a file named `config.toml`:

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

This configuration:

- Listens on `127.0.0.1:9090` (use `0.0.0.0:9090` when Sylvode runs on another host or in a container)
- Requires an HMAC-SHA256 signature made with the secret `my-test-secret` (`allow_unsigned` defaults to `false`)
- Forwards bot tasks to httpbin.org, which answers every `POST` with `200 OK`

## Step 2: Start the Service

```bash
./target/release/sylvode-webhook config.toml
```

You should see (timestamps will differ):

```
2026-10-05T14:43:30.862567Z  INFO sylvode_webhook::app: Loaded 1 agent(s)
2026-10-05T14:43:30.863988Z  INFO sylvode_webhook::app: tunnel subsystem disabled (feature flag or safe mode)
2026-10-05T14:43:30.866171Z  INFO sylvode_webhook::app: sylvode-webhook listening on 127.0.0.1:9090
```

## Step 3: Send a Test Event

Sign a test payload with HMAC-SHA256 over the exact bytes you send, then post it:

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

Response (returned on one line; formatted here):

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

`result` is the agent's outcome: for a `webhook` agent, `webhook: <HTTP status of the target>`, or `webhook_error: ...` when the request could not be sent. `route` shows the values the service read from the payload to choose the agent.

The service logs:

```
INFO sylvode_webhook::handler: Received webhook event: issue.updated
INFO sylvode_webhook::handler: Dispatching to agent: Echo Agent (webhook)
```

## Step 4: Test Filtering

Events that are not bot tasks are acknowledged and ignored:

```bash
PAYLOAD='{"event":"issue.created","data":{"issue":{"id":"1"}}}'
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

Response:

```json
{"reason":"not_bot_task","status":"ignored"}
```

## Step 5: Test Signature Rejection

An invalid signature returns HTTP `401 Unauthorized` with an empty body:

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

A missing signature header is refused the same way, and so is a request whose signature headers disagree with each other.

## Step 6: Point Sylvode at the Service

In Sylvode, create a workspace webhook:

- **URL**: `http://<your-host>:9090/webhook`
- **Secret**: set it explicitly to one of the values in `webhook_secrets` (Sylvode generates a random secret when none is given)
- **Events**: any of `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`
- **Bot user** (`bot_user_id`): the bot user this webhook acts for

The Sylvode API signs each delivery with `X-Webhook-Signature: sha256=<hex>` and also sends `X-Webhook-Event`, `X-Webhook-Delivery` and `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`. It fills `bot_context` (with `is_bot_task = true`, the bot user's id, name and agent type, and a `trigger_reason`) only when the event's issue is assigned to the webhook's bot user, or, for `comment.created`, when the comment mentions that bot user. All other deliveries arrive with `bot_context: null` and are ignored here. Deliveries are not retried.

The Sylvode API refuses webhook URLs that point at private or loopback addresses unless the host is listed in its `[outbound] allowed_hosts` setting.

## Understanding Agent Matching

For a bot task, the service takes the **bot key** -- `bot_context.bot_name`, or `bot_context.bot_id` when there is no name -- and picks the first agent that matches, in this order:

1. **By identity** -- an agent whose `id` equals the bot key exactly, or whose `name` equals it ignoring ASCII case
2. **By type** -- the first agent whose `agent_type` equals `bot_context.bot_agent_type`
3. **By route** -- the first agent that has an `[agents.route]` table matching the event

An agent with an `[agents.route]` table is only chosen in any of these steps when its route constraints match. If no agent matches, the response is `{"status":"no_agent","bot_key":"...","route":{...}}`. See [Agent Types](../agents/index.md#agent-matching-logic) for the details.

## Next Steps

- [Agent Types](../agents/index.md) -- learn about all 5 agent types
- [Executor Reference](../agents/executors.md) -- deep dive into each executor
- [Configuration Reference](../configuration/index.md) -- full TOML schema
