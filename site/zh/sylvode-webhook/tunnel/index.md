# WSS 隧道

WSS 隧道是一条从 Sylvode Webhook 主动发起、连到控制面服务器的出站 WebSocket 连接。控制面不必等待入站 HTTP Webhook，而是通过这条持久连接把任务推送给本服务，由服务交给 `cli` 代理执行。

当服务运行在 NAT 或防火墙之后、无法接收入站 HTTP 请求时，隧道尤为实用。启用隧道后，`POST /webhook` 端点仍可同时正常工作。

## 工作原理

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

1. Sylvode Webhook 向控制面 URL 建立 WebSocket 连接
2. 在升级请求中通过 `Authorization: Bearer <auth_token>` 进行认证
3. 每隔 `heartbeat_secs` 发送一个心跳信封
4. 接收来自控制面的 `task.dispatch` 消息
5. 收到每条消息后立即以 `task.ack` 确认
6. 使用 `cli` 代理异步执行任务
7. 运行结束后发送 `task.result`

## 启用隧道

隧道需要**同时**满足：

1. 特性标志：`features.tunnel_enabled = true`
2. 隧道配置：`tunnel.enabled = true`

并且 `SYLVODE_WEBHOOK_SAFE_MODE`（或旧名称 `OPENPR_WEBHOOK_SAFE_MODE`）不能处于开启状态。否则启动日志会显示 `tunnel subsystem disabled (feature flag or safe mode)`。

`url`、`agent_id` 和 `auth_token` 也必须设置且非空。缺少其中任何一个时，服务会在启动时记录一次 `tunnel enabled but url is missing`（或 `agent_id` / `auth_token`），然后在没有隧道的情况下运行，不会重试。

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

## 消息信封格式

所有隧道消息都是采用以下信封的 JSON 文本帧：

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

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | String（出站消息为 UUID v4） | 消息标识符 |
| `type` | String | 消息类型（见下文） |
| `ts` | Integer | Unix 时间戳（秒） |
| `agent_id` | String | 出站消息中为 `tunnel.agent_id` |
| `payload` | 任意 JSON | 与类型相关的负载 |
| `sig` | String（可选） | 信封的 HMAC-SHA256 签名，格式为 `sha256=<hex>`；未签名时省略 |

## 消息类型

### 出站（服务到控制面）

| 类型 | 触发时机 | 负载 |
|------|----------|------|
| `heartbeat` | 每隔 `heartbeat_secs` | `{"alive": true}` |
| `task.ack` | 收到任务后立即发送 | `{"run_id": "...", "issue_id": "...", "status": "accepted"}` |
| `task.result` | 任务完成后 | `{"run_id": "...", "issue_id": "...", "status": "...", "summary": "..."}` |
| `error` | 拒绝某条入站消息时 | `{"reason": "invalid_json"}`，或 `{"reason": "missing_signature" or "bad_signature", "msg_id": "..."}` |

`task.result` 报告的 `status` 为 `success`、`failed` 或 `timeout`。`summary` 在成功时为 `cli execution completed`，否则为 `cli execution failed` / `cli execution timeout`；当 `cli_enabled` 关闭时为 `cli disabled by feature flag or safe mode`；当没有合适的代理时为 `no cli agent configured`。在 `task.ack` 以及 `no cli agent configured` 结果中，`issue_id` 取自下发消息的 `issue_id`（或从 `body` 中找到的值），可能为 `null`；在其他所有 `task.result` 中，它是从任务 body 中找到的工单 id，找不到时为 `unknown`。

### 入站（控制面到服务）

| 类型 | 用途 | 负载 |
|------|------|------|
| `task.dispatch` | 向本服务下发任务 | `{"run_id": "...", "issue_id": "...", "agent": "...", "body": {...}}` |

其他类型的入站消息以及非文本帧都会被忽略。

## 任务下发流程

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

`task.dispatch` 负载字段（均为可选）：

| 字段 | 类型 | 说明 |
|------|------|------|
| `run_id` | String | 运行标识符；缺省时生成 `run-<uuid>` |
| `issue_id` | String | 在 `task.ack` 中回显的工单 ID；缺省时会像 `{issue_id}` 占位符一样从 `body` 中读取。运行本身（提示词、回调、`task.result`）始终从 body 中读取工单 id |
| `agent` | String | 要使用的 `cli` 代理的 ID。缺省时使用第一个 `cli` 代理；如果设置了但没有任何 `cli` 代理具有该 ID，任务会以 `no cli agent configured` 失败 |
| `body` | Object | 交给代理用于构建提示词的负载；缺省时使用整个 `payload` |

运行遵循 [cli 执行器](../agents/executors.md#cli)的规则，只有一点不同：启用回调时，无论结果如何都会发送结果回调。

## HMAC 信封签名

配置 `tunnel.hmac_secret` 后，每个出站信封都会被签名：

1. 将信封序列化为不含 `sig` 字段的 JSON
2. 使用该密钥对这些字节计算 HMAC-SHA256
3. 将签名以 `sha256=<hex>` 格式写入 `sig` 字段

入站消息按以下顺序检查：

- `require_inbound_sig = true` 且没有 `sig`：拒绝，并回复 `error` 信封（`missing_signature`）
- 设置了 `hmac_secret`，且 `sig` 缺失或不匹配：拒绝，并回复 `error` 信封（`bad_signature`）
- 未设置 `hmac_secret`：不验证 `sig`

因此，仅设置 `hmac_secret` 就已要求每条入站消息都带有有效签名；而只设置 `require_inbound_sig`、不设置 `hmac_secret` 时，仅要求存在 `sig` 字段。

```toml
[tunnel]
hmac_secret = "shared-secret-with-control-plane"
require_inbound_sig = true
```

## 重连行为

隧道客户端会自动重连：

- 初始重试延迟：`reconnect_secs`（默认：3 秒；实际至少为 1）
- 退避：每次尝试后翻倍
- 最大退避：`runtime.tunnel_reconnect_backoff_max_secs`（默认：60 秒；不会低于 `reconnect_secs`）
- 连接成功后重置为基础延迟

不以 `ws://` 或 `wss://` 开头的 URL 会被记录为错误，并按相同节奏重试。

## 并发控制

通过隧道启动的 CLI 运行受 `runtime.cli_max_concurrency` 限制：

```toml
[runtime]
cli_max_concurrency = 2  # Allow 2 concurrent CLI tasks (default: 1)
```

超出限制的任务会等待空闲名额，但其 `task.ack` 仍会立即发送。该限制不适用于通过 `POST /webhook` 到达的 `cli` 任务。

## 配置参考

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `tunnel.enabled` | `false` | 启用/禁用隧道 |
| `tunnel.url` | -- | WebSocket URL（`wss://` 或 `ws://`）；必填 |
| `tunnel.agent_id` | -- | 控制面为本服务注册的标识符；必填，无默认值 |
| `tunnel.auth_token` | -- | 用于认证的 Bearer 令牌；必填 |
| `tunnel.reconnect_secs` | `3` | 基础重连间隔（实际至少为 1） |
| `tunnel.heartbeat_secs` | `20` | 心跳间隔（实际至少为 3） |
| `tunnel.hmac_secret` | -- | 用于签名和验证信封的 HMAC-SHA256 密钥 |
| `tunnel.require_inbound_sig` | `false` | 拒绝不带 `sig` 的入站消息 |

## 安全注意事项

- 生产环境务必使用 `wss://`。每次通过 `ws://` 尝试连接时，服务都会记录 `tunnel using insecure ws:// transport; prefer wss:// in production`。
- `auth_token` 在 WebSocket 升级时作为 HTTP 请求头发送；请使用 TLS。
- 设置 `hmac_secret` 以防止伪造的任务下发。
