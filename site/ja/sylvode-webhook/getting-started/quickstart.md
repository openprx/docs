# クイックスタート

このガイドでは、Webhook 転送エージェントを 1 つだけ持つ Sylvode Webhook をセットアップし、模擬的な配信でテストしたあと、Sylvode の Webhook をこのサービスに向けます。

## ステップ 1: 設定を作成

`config.toml` という名前のファイルを作成します。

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

この設定は次のように動作します。

- `127.0.0.1:9090` でリッスンします（Sylvode が別ホストやコンテナ内で動いている場合は `0.0.0.0:9090` を使います）
- シークレット `my-test-secret` で作成した HMAC-SHA256 署名を要求します（`allow_unsigned` のデフォルトは `false`）
- ボットタスクを httpbin.org に転送します。httpbin.org はすべての `POST` に `200 OK` を返します

## ステップ 2: サービスを起動

```bash
./target/release/sylvode-webhook config.toml
```

次のように表示されるはずです（タイムスタンプは異なります）。

```
2026-10-05T14:43:30.862567Z  INFO sylvode_webhook::app: Loaded 1 agent(s)
2026-10-05T14:43:30.863988Z  INFO sylvode_webhook::app: tunnel subsystem disabled (feature flag or safe mode)
2026-10-05T14:43:30.866171Z  INFO sylvode_webhook::app: sylvode-webhook listening on 127.0.0.1:9090
```

## ステップ 3: テストイベントを送信

送信するバイト列そのものに対して HMAC-SHA256 でテストペイロードに署名し、送信します。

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

レスポンス（実際は 1 行で返ります。ここでは整形しています）：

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

`result` はエージェントの処理結果です。`webhook` エージェントの場合は `webhook: <HTTP status of the target>`、リクエストを送信できなかった場合は `webhook_error: ...` になります。`route` には、サービスがエージェントを選ぶためにペイロードから読み取った値が表示されます。

サービスのログ：

```
INFO sylvode_webhook::handler: Received webhook event: issue.updated
INFO sylvode_webhook::handler: Dispatching to agent: Echo Agent (webhook)
```

## ステップ 4: フィルタリングをテスト

ボットタスクでないイベントは、受領を返したうえで無視されます。

```bash
PAYLOAD='{"event":"issue.created","data":{"issue":{"id":"1"}}}'
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

レスポンス：

```json
{"reason":"not_bot_task","status":"ignored"}
```

## ステップ 5: 署名拒否をテスト

無効な署名には、空のボディとともに HTTP `401 Unauthorized` が返ります。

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

署名ヘッダーがない場合や、複数の署名ヘッダーの内容が互いに一致しない場合も、同じように拒否されます。

## ステップ 6: Sylvode をサービスに向ける

Sylvode でワークスペース Webhook を作成します。

- **URL**：`http://<your-host>:9090/webhook`
- **シークレット**：`webhook_secrets` の値のいずれかを明示的に設定します（指定しない場合、Sylvode はランダムなシークレットを生成します）
- **イベント**：`issue.created`、`issue.updated`、`issue.assigned`、`issue.deleted`、`issue.state_changed`、`comment.created`、`comment.updated`、`comment.deleted`、`label.added`、`label.removed`、`sprint.started`、`sprint.completed`、`ai.task_completed`、`ai.task_failed` のうち任意のもの
- **ボットユーザー**（`bot_user_id`）：この Webhook が代理で動作するボットユーザー

Sylvode API は各配信に `X-Webhook-Signature: sha256=<hex>` で署名し、あわせて `X-Webhook-Event`、`X-Webhook-Delivery`、`User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)` も送信します。`bot_context`（`is_bot_task = true`、ボットユーザーの ID・名前・エージェントタイプ、`trigger_reason` を含む）が設定されるのは、イベント対象のイシューがその Webhook のボットユーザーにアサインされている場合か、`comment.created` でコメントがそのボットユーザーをメンションしている場合だけです。それ以外の配信はすべて `bot_context: null` で届き、このサービスでは無視されます。配信は再試行されません。

Sylvode API は、プライベートアドレスやループバックアドレスを指す Webhook URL を、そのホストが `[outbound] allowed_hosts` 設定に含まれていない限り拒否します。

## エージェントマッチングの理解

ボットタスクに対して、サービスは**ボットキー**（`bot_context.bot_name`、名前がない場合は `bot_context.bot_id`）を取り出し、次の順序で最初に一致したエージェントを選びます。

1. **ID・名前による一致** -- `id` がボットキーと完全に一致するエージェント、または `name` が ASCII の大文字小文字を無視して一致するエージェント
2. **タイプによる一致** -- `agent_type` が `bot_context.bot_agent_type` と等しい最初のエージェント
3. **ルートによる一致** -- イベントに一致する `[agents.route]` テーブルを持つ最初のエージェント

`[agents.route]` テーブルを持つエージェントは、どのステップでも、そのルート制約に一致する場合にのみ選ばれます。一致するエージェントがない場合、レスポンスは `{"status":"no_agent","bot_key":"...","route":{...}}` になります。詳しくは[エージェントタイプ](../agents/index.md#agent-matching-logic)を参照してください。

## 次のステップ

- [エージェントタイプ](../agents/index.md) -- 5 種類のエージェントタイプすべてについて学ぶ
- [エグゼキュータリファレンス](../agents/executors.md) -- 各エグゼキュータの詳細
- [設定リファレンス](../configuration/index.md) -- TOML スキーマの完全版
