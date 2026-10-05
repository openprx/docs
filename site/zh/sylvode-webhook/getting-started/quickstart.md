# 快速上手

本指南将配置一个只包含单个 Webhook 转发代理的 Sylvode Webhook，用模拟投递进行测试，然后把 Sylvode 的 Webhook 指向它。

## 第一步：创建配置文件

创建名为 `config.toml` 的文件：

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

该配置：

- 监听 `127.0.0.1:9090`（如果 Sylvode 运行在另一台主机或容器中，请改用 `0.0.0.0:9090`）
- 要求使用密钥 `my-test-secret` 生成的 HMAC-SHA256 签名（`allow_unsigned` 默认为 `false`）
- 将 bot 任务转发到 httpbin.org，它对每个 `POST` 都返回 `200 OK`

## 第二步：启动服务

```bash
./target/release/sylvode-webhook config.toml
```

你应当看到如下输出（时间戳会不同）：

```
2026-10-05T14:43:30.862567Z  INFO sylvode_webhook::app: Loaded 1 agent(s)
2026-10-05T14:43:30.863988Z  INFO sylvode_webhook::app: tunnel subsystem disabled (feature flag or safe mode)
2026-10-05T14:43:30.866171Z  INFO sylvode_webhook::app: sylvode-webhook listening on 127.0.0.1:9090
```

## 第三步：发送测试事件

对实际发送的字节计算 HMAC-SHA256 签名，然后发送测试负载：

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

响应（实际在一行内返回，此处已格式化）：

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

`result` 是代理的执行结果：对于 `webhook` 代理，结果为 `webhook: <HTTP status of the target>`；如果请求无法发出，则为 `webhook_error: ...`。`route` 显示服务从负载中读取、用于选择代理的值。

服务日志：

```
INFO sylvode_webhook::handler: Received webhook event: issue.updated
INFO sylvode_webhook::handler: Dispatching to agent: Echo Agent (webhook)
```

## 第四步：测试事件过滤

不是 bot 任务的事件会被确认接收并忽略：

```bash
PAYLOAD='{"event":"issue.created","data":{"issue":{"id":"1"}}}'
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

响应：

```json
{"reason":"not_bot_task","status":"ignored"}
```

## 第五步：测试签名拒绝

无效签名会返回 HTTP `401 Unauthorized`，响应体为空：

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

缺少签名请求头的请求同样会被拒绝，多个签名请求头互相不一致的请求也是如此。

## 第六步：将 Sylvode 指向本服务

在 Sylvode 中创建一个工作区 Webhook：

- **URL**：`http://<your-host>:9090/webhook`
- **Secret**：显式设置为 `webhook_secrets` 中的某个值（未指定时 Sylvode 会生成随机密钥）
- **Events**：可选 `issue.created`、`issue.updated`、`issue.assigned`、`issue.deleted`、`issue.state_changed`、`comment.created`、`comment.updated`、`comment.deleted`、`label.added`、`label.removed`、`sprint.started`、`sprint.completed`、`ai.task_completed`、`ai.task_failed` 中的任意事件
- **Bot user**（`bot_user_id`）：该 Webhook 所代表的 bot 用户

Sylvode API 会用 `X-Webhook-Signature: sha256=<hex>` 为每次投递签名，同时发送 `X-Webhook-Event`、`X-Webhook-Delivery` 和 `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`。只有当事件对应的工单指派给了该 Webhook 的 bot 用户，或者对于 `comment.created`，评论中提及了该 bot 用户时，它才会填充 `bot_context`（包含 `is_bot_task = true`、bot 用户的 id、名称和代理类型，以及一个 `trigger_reason`）。其他所有投递到达时都是 `bot_context: null`，会被本服务忽略。投递失败不会重试。

Sylvode API 会拒绝指向私有地址或回环地址的 Webhook URL，除非该主机已列入其 `[outbound] allowed_hosts` 设置。

## 理解代理匹配

对于 bot 任务，服务取 **bot key**（即 `bot_context.bot_name`，没有名称时取 `bot_context.bot_id`），并按以下顺序选出第一个匹配的代理：

1. **按身份** -- `id` 与 bot key 完全相同，或 `name` 与其在忽略 ASCII 大小写时相同的代理
2. **按类型** -- 第一个 `agent_type` 等于 `bot_context.bot_agent_type` 的代理
3. **按路由** -- 第一个拥有与事件匹配的 `[agents.route]` 表的代理

带有 `[agents.route]` 表的代理，在上述任一步骤中都只有在其路由约束匹配时才会被选中。如果没有代理匹配，响应为 `{"status":"no_agent","bot_key":"...","route":{...}}`。详情参见[代理类型](../agents/index.md#agent-matching-logic)。

## 下一步

- [代理类型](../agents/index.md) -- 了解全部 5 种代理类型
- [执行器详解](../agents/executors.md) -- 深入了解每种执行器
- [配置参考](../configuration/index.md) -- 完整的 TOML 配置说明
