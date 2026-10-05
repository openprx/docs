# 빠른 시작

이 가이드는 웹훅 전달 에이전트 하나로 Sylvode Webhook을 설정하고, 시뮬레이션 전달로 테스트한 다음, Sylvode 웹훅이 이 서비스를 가리키도록 설정하는 과정을 안내합니다.

## 1단계: 설정 파일 생성

`config.toml` 파일을 생성합니다.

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

이 설정은 다음과 같이 동작합니다.

- `127.0.0.1:9090`에서 수신 대기합니다(Sylvode가 다른 호스트나 컨테이너에서 실행되면 `0.0.0.0:9090`을 사용하세요)
- 시크릿 `my-test-secret`으로 만든 HMAC-SHA256 서명을 요구합니다(`allow_unsigned`의 기본값은 `false`)
- 봇 작업을 httpbin.org로 전달하며, httpbin.org는 모든 `POST`에 `200 OK`로 응답합니다

## 2단계: 서비스 시작

```bash
./target/release/sylvode-webhook config.toml
```

다음과 같은 출력이 표시되어야 합니다(타임스탬프는 다릅니다).

```
2026-10-05T14:43:30.862567Z  INFO sylvode_webhook::app: Loaded 1 agent(s)
2026-10-05T14:43:30.863988Z  INFO sylvode_webhook::app: tunnel subsystem disabled (feature flag or safe mode)
2026-10-05T14:43:30.866171Z  INFO sylvode_webhook::app: sylvode-webhook listening on 127.0.0.1:9090
```

## 3단계: 테스트 이벤트 전송

전송할 바이트 그대로에 대해 HMAC-SHA256으로 테스트 페이로드에 서명한 뒤 POST합니다.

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

응답(실제로는 한 줄로 반환되며, 여기서는 보기 좋게 정리했습니다):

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

`result`는 에이전트의 처리 결과입니다. `webhook` 에이전트의 경우 `webhook: <HTTP status of the target>`이며, 요청을 보내지 못하면 `webhook_error: ...`입니다. `route`는 서비스가 에이전트를 선택하기 위해 페이로드에서 읽은 값을 보여 줍니다.

서비스 로그:

```
INFO sylvode_webhook::handler: Received webhook event: issue.updated
INFO sylvode_webhook::handler: Dispatching to agent: Echo Agent (webhook)
```

## 4단계: 필터링 테스트

봇 작업이 아닌 이벤트는 수신 확인 후 무시됩니다.

```bash
PAYLOAD='{"event":"issue.created","data":{"issue":{"id":"1"}}}'
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

응답:

```json
{"reason":"not_bot_task","status":"ignored"}
```

## 5단계: 서명 거부 테스트

잘못된 서명은 빈 본문과 함께 HTTP `401 Unauthorized`를 반환합니다.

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

서명 헤더가 없는 요청도, 서명 헤더끼리 서로 일치하지 않는 요청도 같은 방식으로 거부됩니다.

## 6단계: Sylvode가 서비스를 가리키도록 설정

Sylvode에서 워크스페이스 웹훅을 생성합니다.

- **URL**: `http://<your-host>:9090/webhook`
- **Secret**: `webhook_secrets`의 값 중 하나로 명시적으로 설정합니다(지정하지 않으면 Sylvode가 임의의 시크릿을 생성합니다)
- **Events**: `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed` 중 원하는 것
- **봇 사용자** (`bot_user_id`): 이 웹훅이 대신하여 동작하는 봇 사용자

Sylvode API는 각 전달에 `X-Webhook-Signature: sha256=<hex>`로 서명하고, `X-Webhook-Event`, `X-Webhook-Delivery`, `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`도 함께 보냅니다. `bot_context`(`is_bot_task = true`, 봇 사용자의 id, 이름, 에이전트 타입, 그리고 `trigger_reason` 포함)는 이벤트의 이슈가 웹훅의 봇 사용자에게 할당되어 있을 때, 또는 `comment.created`의 경우 댓글이 그 봇 사용자를 멘션할 때만 채워집니다. 그 밖의 모든 전달은 `bot_context: null`로 도착하며 이 서비스에서 무시됩니다. 전달은 재시도되지 않습니다.

Sylvode API는 사설 주소나 루프백 주소를 가리키는 웹훅 URL을 거부합니다. 단, 해당 호스트가 `[outbound] allowed_hosts` 설정에 등록되어 있으면 예외입니다.

## 에이전트 매칭 이해

봇 작업에 대해 서비스는 **봇 키**(`bot_context.bot_name`, 이름이 없으면 `bot_context.bot_id`)를 가져와 다음 순서로 매칭되는 첫 번째 에이전트를 선택합니다.

1. **식별자 기준** -- `id`가 봇 키와 정확히 일치하거나, `name`이 ASCII 대소문자를 무시하고 일치하는 에이전트
2. **타입 기준** -- `agent_type`이 `bot_context.bot_agent_type`과 일치하는 첫 번째 에이전트
3. **라우트 기준** -- 이벤트와 매칭되는 `[agents.route]` 테이블을 가진 첫 번째 에이전트

`[agents.route]` 테이블이 있는 에이전트는 어느 단계에서든 라우트 제약 조건이 매칭될 때만 선택됩니다. 매칭되는 에이전트가 없으면 응답은 `{"status":"no_agent","bot_key":"...","route":{...}}`입니다. 자세한 내용은 [에이전트 타입](../agents/index.md#agent-matching-logic)을 참조하세요.

## 다음 단계

- [에이전트 타입](../agents/index.md) -- 5가지 에이전트 타입 모두 알아보기
- [실행기 레퍼런스](../agents/executors.md) -- 각 실행기 심층 분석
- [설정 레퍼런스](../configuration/index.md) -- 전체 TOML 스키마
