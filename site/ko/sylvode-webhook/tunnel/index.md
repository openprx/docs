# WSS 터널

WSS 터널은 Sylvode Webhook에서 컨트롤 플레인 서버로 나가는 아웃바운드 WebSocket 연결입니다. 인바운드 HTTP 웹훅을 기다리는 대신, 컨트롤 플레인이 이 영구 연결을 통해 서비스로 태스크를 푸시하고, 서비스는 `cli` 에이전트로 태스크를 실행합니다.

이는 서비스가 NAT 또는 방화벽 뒤에서 실행되어 인바운드 HTTP 요청을 받을 수 없을 때 유용합니다. `POST /webhook` 엔드포인트는 터널과 함께 계속 동작합니다.

## 동작 방식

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

1. Sylvode Webhook이 컨트롤 플레인 URL로 WebSocket 연결을 엽니다
2. 업그레이드 요청에 `Authorization: Bearer <auth_token>`을 실어 인증합니다
3. `heartbeat_secs`마다 하트비트 엔벨로프를 전송합니다
4. 컨트롤 플레인으로부터 `task.dispatch` 메시지를 수신합니다
5. 각 메시지를 즉시 `task.ack`로 확인합니다
6. `cli` 에이전트로 태스크를 비동기 실행합니다
7. 실행이 완료되면 `task.result`를 보냅니다

## 터널 활성화

터널을 사용하려면 다음 **두 가지가 모두** 필요합니다.

1. 기능 플래그: `features.tunnel_enabled = true`
2. 터널 섹션: `tunnel.enabled = true`

또한 `SYLVODE_WEBHOOK_SAFE_MODE`(또는 레거시 `OPENPR_WEBHOOK_SAFE_MODE`)가 켜져 있으면 안 됩니다. 그렇지 않으면 시작 로그에 `tunnel subsystem disabled (feature flag or safe mode)`가 표시됩니다.

`url`, `agent_id`, `auth_token`도 설정되어 있어야 하며 비어 있으면 안 됩니다. 하나라도 없으면 서비스는 시작 시 `tunnel enabled but url is missing`(또는 `agent_id` / `auth_token`)을 한 번 로깅하고 터널 없이 실행되며, 재시도하지 않습니다.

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

## 메시지 엔벨로프 형식

모든 터널 메시지는 다음 엔벨로프를 가진 JSON 텍스트 프레임입니다.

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

| 필드 | 타입 | 설명 |
|-------|------|-------------|
| `id` | String (아웃바운드 메시지는 UUID v4) | 메시지 식별자 |
| `type` | String | 메시지 타입 (아래 참조) |
| `ts` | Integer | Unix 타임스탬프 (초) |
| `agent_id` | String | 아웃바운드 메시지에서는 `tunnel.agent_id` |
| `payload` | 임의의 JSON | 타입별 페이로드 |
| `sig` | String (선택적) | 엔벨로프의 HMAC-SHA256 값 `sha256=<hex>`. 서명하지 않으면 생략됨 |

## 메시지 타입

### 아웃바운드 (서비스 → 컨트롤 플레인)

| 타입 | 시점 | 페이로드 |
|------|------|---------|
| `heartbeat` | `heartbeat_secs`마다 | `{"alive": true}` |
| `task.ack` | 태스크 수신 즉시 | `{"run_id": "...", "issue_id": "...", "status": "accepted"}` |
| `task.result` | 태스크 완료 후 | `{"run_id": "...", "issue_id": "...", "status": "...", "summary": "..."}` |
| `error` | 인바운드 메시지를 거부할 때 | `{"reason": "invalid_json"}` 또는 `{"reason": "missing_signature" or "bad_signature", "msg_id": "..."}` |

`task.result`는 `status`로 `success`, `failed` 또는 `timeout`을 보고합니다. `summary`는 성공 시 `cli execution completed`, 그 외에는 `cli execution failed` / `cli execution timeout`이며, `cli_enabled`가 꺼져 있으면 `cli disabled by feature flag or safe mode`, 적합한 에이전트가 없으면 `no cli agent configured`입니다. `task.ack`와 `no cli agent configured` 결과에서 `issue_id`는 디스패치의 `issue_id`(또는 `body`에서 찾은 값)이며 `null`일 수 있습니다. 그 밖의 모든 `task.result`에서는 태스크 body에서 찾은 이슈 id이거나 `unknown`입니다.

### 인바운드 (컨트롤 플레인 → 서비스)

| 타입 | 목적 | 페이로드 |
|------|---------|---------|
| `task.dispatch` | 이 서비스에 태스크 할당 | `{"run_id": "...", "issue_id": "...", "agent": "...", "body": {...}}` |

그 밖의 타입의 인바운드 메시지와 텍스트가 아닌 프레임은 무시됩니다.

## 태스크 디스패치 흐름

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

`task.dispatch` 페이로드 필드(모두 선택 사항):

| 필드 | 타입 | 설명 |
|-------|------|-------------|
| `run_id` | String | 실행 식별자. 없으면 `run-<uuid>`가 생성됨 |
| `issue_id` | String | `task.ack`에 그대로 담겨 돌아가는 이슈 ID. 없으면 `{issue_id}` 플레이스홀더와 같은 방식으로 `body`에서 읽음. 실행 자체(프롬프트, 콜백, `task.result`)는 항상 body에서 이슈 id를 읽음 |
| `agent` | String | 사용할 `cli` 에이전트의 ID. 없으면 첫 번째 `cli` 에이전트가 사용되고, 설정했는데 그 ID를 가진 `cli` 에이전트가 없으면 태스크가 `no cli agent configured`로 실패함 |
| `body` | Object | 프롬프트를 만들기 위해 에이전트에 전달되는 페이로드. 없으면 `payload` 전체가 사용됨 |

실행은 [cli 실행기](../agents/executors.md#cli) 규칙을 따르되 한 가지가 다릅니다. 콜백이 활성화되어 있으면 모든 결과에 대해 결과 콜백이 전송됩니다.

## HMAC 엔벨로프 서명

`tunnel.hmac_secret`이 설정되면 모든 아웃바운드 엔벨로프에 서명합니다.

1. 엔벨로프를 `sig` 필드 없이 JSON으로 직렬화합니다
2. 시크릿을 사용해 그 바이트에 대해 HMAC-SHA256을 계산합니다
3. 서명을 `sig` 필드에 `sha256=<hex>` 형식으로 설정합니다

인바운드 메시지는 다음 순서로 검사합니다.

- `require_inbound_sig = true`이고 `sig`가 없음: `error` 엔벨로프(`missing_signature`)로 거부
- `hmac_secret`이 설정되어 있고 `sig`가 없거나 일치하지 않음: `error` 엔벨로프(`bad_signature`)로 거부
- `hmac_secret`이 설정되지 않음: `sig`를 검증하지 않음

따라서 `hmac_secret`만 설정해도 모든 인바운드 메시지에 유효한 서명이 요구됩니다. `hmac_secret` 없이 `require_inbound_sig`만 설정하면 `sig` 필드가 존재하는지만 요구합니다.

```toml
[tunnel]
hmac_secret = "shared-secret-with-control-plane"
require_inbound_sig = true
```

## 재연결 동작

터널 클라이언트는 자동으로 재연결합니다.

- 초기 재시도 지연: `reconnect_secs` (기본값: 3초, 최소 1초가 적용됨)
- 백오프: 시도할 때마다 두 배로 증가
- 최대 백오프: `runtime.tunnel_reconnect_backoff_max_secs` (기본값: 60초, `reconnect_secs`보다 작아지지 않음)
- 연결에 성공하면 기본 지연으로 리셋

`ws://` 또는 `wss://`로 시작하지 않는 URL은 오류로 로깅되고 같은 일정으로 재시도됩니다.

## 동시성 제어

터널을 통해 시작된 CLI 실행은 `runtime.cli_max_concurrency`로 제한됩니다.

```toml
[runtime]
cli_max_concurrency = 2  # Allow 2 concurrent CLI tasks (default: 1)
```

제한을 초과한 태스크는 빈 슬롯이 생길 때까지 기다리며, 이때도 `task.ack`는 즉시 전송됩니다. 이 제한은 `POST /webhook`을 통해 들어온 `cli` 태스크에는 적용되지 않습니다.

## 설정 레퍼런스

| 필드 | 기본값 | 설명 |
|-------|---------|-------------|
| `tunnel.enabled` | `false` | 터널 활성화/비활성화 |
| `tunnel.url` | -- | WebSocket URL (`wss://` 또는 `ws://`). 필수 |
| `tunnel.agent_id` | -- | 컨트롤 플레인이 이 서비스에 등록한 식별자. 필수이며 기본값 없음 |
| `tunnel.auth_token` | -- | 인증용 Bearer 토큰. 필수 |
| `tunnel.reconnect_secs` | `3` | 기본 재연결 간격 (최소 1이 적용됨) |
| `tunnel.heartbeat_secs` | `20` | 하트비트 간격 (최소 3이 적용됨) |
| `tunnel.hmac_secret` | -- | 엔벨로프 서명 및 검증용 HMAC-SHA256 시크릿 |
| `tunnel.require_inbound_sig` | `false` | `sig`가 없는 인바운드 메시지 거부 |

## 보안 참고 사항

- 프로덕션에서는 항상 `wss://`를 사용하세요. `ws://`로 연결을 시도할 때마다 서비스가 `tunnel using insecure ws:// transport; prefer wss:// in production`을 로깅합니다.
- `auth_token`은 WebSocket 업그레이드 중에 HTTP 헤더로 전송되므로 TLS를 사용하세요.
- 위조된 태스크 디스패치를 막으려면 `hmac_secret`을 설정하세요.
