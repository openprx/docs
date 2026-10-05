# WSS Tunnel

The WSS tunnel is an outbound WebSocket connection from Sylvode Webhook to a control plane server. Instead of waiting for inbound HTTP webhooks, the control plane pushes tasks to the service over the persistent connection, and the service runs them with a `cli` agent.

This is useful when the service runs behind NAT or a firewall and cannot receive inbound HTTP requests. The `POST /webhook` endpoint keeps working alongside the tunnel.

## How It Works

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

1. Sylvode Webhook opens a WebSocket connection to the control plane URL
2. It authenticates with `Authorization: Bearer <auth_token>` on the upgrade request
3. It sends a heartbeat envelope every `heartbeat_secs`
4. It receives `task.dispatch` messages from the control plane
5. It acknowledges each one immediately with `task.ack`
6. It runs the task asynchronously with a `cli` agent
7. It sends `task.result` when the run completes

## Enabling the Tunnel

The tunnel requires **both**:

1. Feature flag: `features.tunnel_enabled = true`
2. Tunnel section: `tunnel.enabled = true`

and `SYLVODE_WEBHOOK_SAFE_MODE` (or the legacy `OPENPR_WEBHOOK_SAFE_MODE`) must not be on. Otherwise the startup log shows `tunnel subsystem disabled (feature flag or safe mode)`.

`url`, `agent_id` and `auth_token` must also be set and non-empty. If one is missing, the service logs `tunnel enabled but url is missing` (or `agent_id` / `auth_token`) once at startup and runs without the tunnel; it does not retry.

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

## Message Envelope Format

All tunnel messages are JSON text frames with this envelope:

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

| Field | Type | Description |
|-------|------|-------------|
| `id` | String (UUID v4 for outbound messages) | Message identifier |
| `type` | String | Message type (see below) |
| `ts` | Integer | Unix timestamp (seconds) |
| `agent_id` | String | `tunnel.agent_id` for outbound messages |
| `payload` | Any JSON | Type-specific payload |
| `sig` | String (optional) | `sha256=<hex>` HMAC-SHA256 of the envelope; omitted when not signed |

## Message Types

### Outbound (service to control plane)

| Type | When | Payload |
|------|------|---------|
| `heartbeat` | Every `heartbeat_secs` | `{"alive": true}` |
| `task.ack` | Immediately on receiving a task | `{"run_id": "...", "issue_id": "...", "status": "accepted"}` |
| `task.result` | After the task completes | `{"run_id": "...", "issue_id": "...", "status": "...", "summary": "..."}` |
| `error` | On a rejected inbound message | `{"reason": "invalid_json"}`, or `{"reason": "missing_signature" or "bad_signature", "msg_id": "..."}` |

`task.result` reports `status` `success`, `failed` or `timeout`. The `summary` is `cli execution completed` on success, `cli execution failed` / `cli execution timeout` otherwise, `cli disabled by feature flag or safe mode` when `cli_enabled` is off, or `no cli agent configured` when no suitable agent exists. In `task.ack` and in a `no cli agent configured` result, `issue_id` is the dispatch's `issue_id` (or the one found in `body`) and can be `null`; in every other `task.result` it is the issue id found in the task body, or `unknown`.

### Inbound (control plane to service)

| Type | Purpose | Payload |
|------|---------|---------|
| `task.dispatch` | Assign a task to this service | `{"run_id": "...", "issue_id": "...", "agent": "...", "body": {...}}` |

Inbound messages of any other type, and non-text frames, are ignored.

## Task Dispatch Flow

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

The `task.dispatch` payload fields (all optional):

| Field | Type | Description |
|-------|------|-------------|
| `run_id` | String | Run identifier; `run-<uuid>` is generated when missing |
| `issue_id` | String | Issue ID echoed in `task.ack`; when missing it is read from `body` like the `{issue_id}` placeholder. The run itself (prompt, callbacks, `task.result`) always reads the issue id from the body |
| `agent` | String | ID of the `cli` agent to use. When missing, the first `cli` agent is used; when set but no `cli` agent has that ID, the task fails with `no cli agent configured` |
| `body` | Object | Payload given to the agent for building the prompt; when missing, the whole `payload` is used |

The run follows the [cli executor](../agents/executors.md#cli) rules, with one difference: when callbacks are enabled, a result callback is sent for every outcome.

## HMAC Envelope Signing

When `tunnel.hmac_secret` is configured, every outbound envelope is signed:

1. The envelope is serialized to JSON without the `sig` field
2. HMAC-SHA256 is computed over those bytes using the secret
3. The signature is set as `sha256=<hex>` in the `sig` field

Inbound messages are checked in this order:

- `require_inbound_sig = true` and no `sig`: rejected with an `error` envelope (`missing_signature`)
- `hmac_secret` set and `sig` missing or not matching: rejected with an `error` envelope (`bad_signature`)
- `hmac_secret` not set: `sig` is not verified

So `hmac_secret` alone already requires a valid signature on every inbound message; `require_inbound_sig` without `hmac_secret` only requires that a `sig` field is present.

```toml
[tunnel]
hmac_secret = "shared-secret-with-control-plane"
require_inbound_sig = true
```

## Reconnection Behavior

The tunnel client reconnects automatically:

- Initial retry delay: `reconnect_secs` (default: 3 seconds; at least 1 is used)
- Backoff: doubles after each attempt
- Maximum backoff: `runtime.tunnel_reconnect_backoff_max_secs` (default: 60 seconds; never below `reconnect_secs`)
- Resets to the base delay after a successful connection

A URL that does not start with `ws://` or `wss://` is logged as an error and retried on the same schedule.

## Concurrency Control

CLI runs started through the tunnel are limited by `runtime.cli_max_concurrency`:

```toml
[runtime]
cli_max_concurrency = 2  # Allow 2 concurrent CLI tasks (default: 1)
```

Tasks over the limit wait for a free slot; their `task.ack` is still sent immediately. The limit does not apply to `cli` tasks that arrive through `POST /webhook`.

## Configuration Reference

| Field | Default | Description |
|-------|---------|-------------|
| `tunnel.enabled` | `false` | Enable/disable the tunnel |
| `tunnel.url` | -- | WebSocket URL (`wss://` or `ws://`); required |
| `tunnel.agent_id` | -- | Identifier the control plane registered for this service; required, no default |
| `tunnel.auth_token` | -- | Bearer token for authentication; required |
| `tunnel.reconnect_secs` | `3` | Base reconnect interval (at least 1 is used) |
| `tunnel.heartbeat_secs` | `20` | Heartbeat interval (at least 3 is used) |
| `tunnel.hmac_secret` | -- | HMAC-SHA256 secret for signing and verifying envelopes |
| `tunnel.require_inbound_sig` | `false` | Reject inbound messages without `sig` |

## Security Notes

- Always use `wss://` in production. The service logs `tunnel using insecure ws:// transport; prefer wss:// in production` on each connection attempt over `ws://`.
- The `auth_token` is sent as an HTTP header during the WebSocket upgrade; use TLS.
- Set `hmac_secret` to prevent spoofed task dispatches.
