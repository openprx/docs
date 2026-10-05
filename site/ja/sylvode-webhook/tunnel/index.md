# WSS トンネル

WSS トンネルは、Sylvode Webhook からコントロールプレーンサーバーへの送信方向の WebSocket 接続です。受信 HTTP Webhook を待つ代わりに、コントロールプレーンがこの永続的な接続を通じてサービスにタスクをプッシュし、サービスはそれを `cli` エージェントで実行します。

これは、サービスが NAT やファイアウォールの背後で動いていて、受信 HTTP リクエストを受け付けられない場合に便利です。`POST /webhook` エンドポイントはトンネルと並行して引き続き動作します。

## 動作の仕組み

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

1. Sylvode Webhook がコントロールプレーンの URL への WebSocket 接続を開きます
2. アップグレードリクエストで `Authorization: Bearer <auth_token>` を使って認証します
3. `heartbeat_secs` ごとにハートビートのエンベロープを送信します
4. コントロールプレーンから `task.dispatch` メッセージを受信します
5. 受信したメッセージごとに、ただちに `task.ack` で受領を返します
6. `cli` エージェントでタスクを非同期に実行します
7. 実行が完了すると `task.result` を送信します

## トンネルの有効化

トンネルには次の**両方**が必要です。

1. フィーチャーフラグ：`features.tunnel_enabled = true`
2. トンネルセクション：`tunnel.enabled = true`

さらに、`SYLVODE_WEBHOOK_SAFE_MODE`（またはレガシーの `OPENPR_WEBHOOK_SAFE_MODE`）が有効になっていてはいけません。条件を満たさない場合、起動ログに `tunnel subsystem disabled (feature flag or safe mode)` と表示されます。

`url`、`agent_id`、`auth_token` も設定され、空でない必要があります。いずれかが欠けている場合、サービスは起動時に一度だけ `tunnel enabled but url is missing`（または `agent_id` / `auth_token`）とログに記録し、トンネルなしで動作します。再試行はしません。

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

## メッセージエンベロープフォーマット

トンネルのメッセージはすべて JSON テキストフレームで、次のエンベロープを使います。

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

| フィールド | タイプ | 説明 |
|-------|------|-------------|
| `id` | String（送信メッセージでは UUID v4） | メッセージ識別子 |
| `type` | String | メッセージタイプ（下記参照） |
| `ts` | Integer | Unix タイムスタンプ（秒） |
| `agent_id` | String | 送信メッセージでは `tunnel.agent_id` |
| `payload` | 任意の JSON | タイプ固有のペイロード |
| `sig` | String（オプション） | エンベロープの HMAC-SHA256 を表す `sha256=<hex>`。署名しない場合は省略されます |

## メッセージタイプ

### 送信（サービスからコントロールプレーンへ）

| タイプ | タイミング | ペイロード |
|------|------|---------|
| `heartbeat` | `heartbeat_secs` ごと | `{"alive": true}` |
| `task.ack` | タスク受信直後 | `{"run_id": "...", "issue_id": "...", "status": "accepted"}` |
| `task.result` | タスク完了後 | `{"run_id": "...", "issue_id": "...", "status": "...", "summary": "..."}` |
| `error` | 受信メッセージを拒否したとき | `{"reason": "invalid_json"}`、または `{"reason": "missing_signature" or "bad_signature", "msg_id": "..."}` |

`task.result` の `status` は `success`、`failed`、`timeout` のいずれかです。`summary` は、成功時は `cli execution completed`、それ以外は `cli execution failed` / `cli execution timeout`、`cli_enabled` がオフのときは `cli disabled by feature flag or safe mode`、適切なエージェントが存在しないときは `no cli agent configured` になります。`task.ack` と、`no cli agent configured` の結果では、`issue_id` はディスパッチの `issue_id`（または `body` から見つかったもの）で、`null` になることもあります。それ以外のすべての `task.result` では、タスクのボディから見つかったイシュー ID、または `unknown` になります。

### 受信（コントロールプレーンからサービスへ）

| タイプ | 目的 | ペイロード |
|------|---------|---------|
| `task.dispatch` | このサービスにタスクを割り当てる | `{"run_id": "...", "issue_id": "...", "agent": "...", "body": {...}}` |

これ以外のタイプの受信メッセージと、テキスト以外のフレームは無視されます。

## タスクディスパッチフロー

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

`task.dispatch` のペイロードフィールド（すべてオプション）：

| フィールド | タイプ | 説明 |
|-------|------|-------------|
| `run_id` | String | 実行の識別子。省略時は `run-<uuid>` が生成されます |
| `issue_id` | String | `task.ack` でそのまま返されるイシュー ID。省略時は `{issue_id}` プレースホルダーと同じ方法で `body` から読み取られます。実行そのもの（プロンプト、コールバック、`task.result`）は、常にボディからイシュー ID を読み取ります |
| `agent` | String | 使用する `cli` エージェントの ID。省略時は最初の `cli` エージェントが使われます。指定されていてもその ID を持つ `cli` エージェントがない場合、タスクは `no cli agent configured` で失敗します |
| `body` | Object | プロンプト作成のためにエージェントに渡すペイロード。省略時は `payload` 全体が使われます |

実行は [cli エグゼキュータ](../agents/executors.md#cli)のルールに従いますが、違いが 1 つあります。コールバックが有効な場合、どの結果でも結果コールバックが送信されます。

## HMAC エンベロープ署名

`tunnel.hmac_secret` が設定されている場合、すべての送信エンベロープに署名されます。

1. エンベロープを `sig` フィールドなしで JSON にシリアライズします
2. そのバイト列に対し、シークレットを使って HMAC-SHA256 を計算します
3. 署名を `sha256=<hex>` として `sig` フィールドに設定します

受信メッセージは次の順序でチェックされます。

- `require_inbound_sig = true` で `sig` がない場合：`error` エンベロープ（`missing_signature`）で拒否されます
- `hmac_secret` が設定されていて、`sig` がないか一致しない場合：`error` エンベロープ（`bad_signature`）で拒否されます
- `hmac_secret` が設定されていない場合：`sig` は検証されません

つまり、`hmac_secret` だけで、すべての受信メッセージに有効な署名が必須になります。`hmac_secret` なしの `require_inbound_sig` は、`sig` フィールドが存在することだけを要求します。

```toml
[tunnel]
hmac_secret = "shared-secret-with-control-plane"
require_inbound_sig = true
```

## 再接続の動作

トンネルクライアントは自動的に再接続します。

- 初回のリトライ遅延：`reconnect_secs`（デフォルト：3 秒、最低でも 1 が使われます）
- バックオフ：試行のたびに 2 倍になります
- 最大バックオフ：`runtime.tunnel_reconnect_backoff_max_secs`（デフォルト：60 秒、`reconnect_secs` を下回ることはありません）
- 接続に成功するとベース遅延にリセットされます

`ws://` または `wss://` で始まらない URL はエラーとしてログに記録され、同じスケジュールで再試行されます。

## 並行性制御

トンネル経由で開始された CLI 実行は、`runtime.cli_max_concurrency` で制限されます。

```toml
[runtime]
cli_max_concurrency = 2  # Allow 2 concurrent CLI tasks (default: 1)
```

上限を超えたタスクは空きスロットを待ちますが、その `task.ack` はただちに送信されます。この上限は、`POST /webhook` 経由で届いた `cli` タスクには適用されません。

## 設定リファレンス

| フィールド | デフォルト | 説明 |
|-------|---------|-------------|
| `tunnel.enabled` | `false` | トンネルの有効/無効 |
| `tunnel.url` | -- | WebSocket URL（`wss://` または `ws://`）。必須 |
| `tunnel.agent_id` | -- | コントロールプレーンがこのサービスに登録した識別子。必須で、デフォルトはありません |
| `tunnel.auth_token` | -- | 認証用の Bearer トークン。必須 |
| `tunnel.reconnect_secs` | `3` | 再接続のベース間隔（最低でも 1 が使われます） |
| `tunnel.heartbeat_secs` | `20` | ハートビート間隔（最低でも 3 が使われます） |
| `tunnel.hmac_secret` | -- | エンベロープの署名と検証に使う HMAC-SHA256 シークレット |
| `tunnel.require_inbound_sig` | `false` | `sig` のない受信メッセージを拒否する |

## セキュリティに関する注意

- プロダクションでは必ず `wss://` を使ってください。`ws://` での接続を試みるたびに、サービスは `tunnel using insecure ws:// transport; prefer wss:// in production` とログに記録します。
- `auth_token` は WebSocket アップグレード時に HTTP ヘッダーとして送信されます。TLS を使ってください。
- なりすましのタスクディスパッチを防ぐため、`hmac_secret` を設定してください。
