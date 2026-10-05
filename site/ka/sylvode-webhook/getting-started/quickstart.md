# სწრაფი დაწყება

ეს სახელმძღვანელო Sylvode Webhook-ს მართავს ერთი webhook-ის გადამგზავნი აგენტით, ამოწმებს მას სიმულირებული მიწოდებებით, შემდეგ კი Sylvode-ს webhook-ს მასზე მიუთითებს.

## ნაბიჯი 1: კონფიგურაციის შექმნა

შექმენით ფაილი სახელით `config.toml`:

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

ეს კონფიგურაცია:

- უსმენს `127.0.0.1:9090`-ს (გამოიყენეთ `0.0.0.0:9090`, როცა Sylvode სხვა ჰოსტზე ან კონტეინერში მუშაობს)
- მოითხოვს HMAC-SHA256 ხელმოწერას, შექმნილს საიდუმლოთი `my-test-secret` (`allow_unsigned` ნაგულისხმევად `false`-ია)
- ბოტის ამოცანებს გადაუგზავნის httpbin.org-ს, რომელიც ყოველ `POST`-ს `200 OK`-ით პასუხობს

## ნაბიჯი 2: სერვისის გაშვება

```bash
./target/release/sylvode-webhook config.toml
```

უნდა დაინახოთ (დროის ნიშნულები განსხვავებული იქნება):

```
2026-10-05T14:43:30.862567Z  INFO sylvode_webhook::app: Loaded 1 agent(s)
2026-10-05T14:43:30.863988Z  INFO sylvode_webhook::app: tunnel subsystem disabled (feature flag or safe mode)
2026-10-05T14:43:30.866171Z  INFO sylvode_webhook::app: sylvode-webhook listening on 127.0.0.1:9090
```

## ნაბიჯი 3: სატესტო მოვლენის გაგზავნა

მოაწერეთ ხელი სატესტო მონაცემებს HMAC-SHA256-ით ზუსტად იმ ბაიტებზე, რომლებსაც აგზავნით, შემდეგ კი გაგზავნეთ:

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

პასუხი (ბრუნდება ერთ ხაზზე; აქ დაფორმატებულია):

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

`result` აგენტის შედეგია: `webhook` აგენტისთვის `webhook: <HTTP status of the target>`, ან `webhook_error: ...`, როცა მოთხოვნის გაგზავნა ვერ მოხერხდა. `route` აჩვენებს მნიშვნელობებს, რომლებიც სერვისმა მონაცემებიდან წაიკითხა აგენტის ასარჩევად.

სერვისი ჟურნალში წერს:

```
INFO sylvode_webhook::handler: Received webhook event: issue.updated
INFO sylvode_webhook::handler: Dispatching to agent: Echo Agent (webhook)
```

## ნაბიჯი 4: ფილტრაციის შემოწმება

მოვლენები, რომლებიც ბოტის ამოცანები არ არის, დადასტურებულია და უგულებელყოფილი:

```bash
PAYLOAD='{"event":"issue.created","data":{"issue":{"id":"1"}}}'
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

პასუხი:

```json
{"reason":"not_bot_task","status":"ignored"}
```

## ნაბიჯი 5: ხელმოწერის უარყოფის შემოწმება

არასწორი ხელმოწერა აბრუნებს HTTP `401 Unauthorized`-ს ცარიელი შიგთავსით:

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

ხელმოწერის header-ის არარსებობის შემთხვევაში მოთხოვნა ასევე უარყოფილია, ისევე როგორც მოთხოვნა, რომლის ხელმოწერის header-ები ერთმანეთს არ ემთხვევა.

## ნაბიჯი 6: Sylvode-ს მიმართვა სერვისზე

Sylvode-ში შექმენით სამუშაო სივრცის webhook:

- **URL**: `http://<your-host>:9090/webhook`
- **საიდუმლო**: ცხადად დააყენეთ `webhook_secrets`-ის ერთ-ერთ მნიშვნელობაზე (Sylvode შემთხვევით საიდუმლოს აგენერირებს, თუ ის მითითებული არ არის)
- **მოვლენები**: ნებისმიერი შემდეგიდან: `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`
- **ბოტ-მომხმარებელი** (`bot_user_id`): ბოტ-მომხმარებელი, რომლის სახელითაც ეს webhook მოქმედებს

Sylvode API თითოეულ მიწოდებას ხელს აწერს `X-Webhook-Signature: sha256=<hex>`-ით და ასევე აგზავნის `X-Webhook-Event`-ს, `X-Webhook-Delivery`-სა და `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`-ს. ის `bot_context`-ს ავსებს (`is_bot_task = true`-ით, ბოტ-მომხმარებლის id-ით, სახელითა და აგენტის ტიპით, და `trigger_reason`-ით) მხოლოდ მაშინ, როცა მოვლენის issue webhook-ის ბოტ-მომხმარებელზეა მინიჭებული, ან, `comment.created`-ის შემთხვევაში, როცა კომენტარი ამ ბოტ-მომხმარებელს მოიხსენიებს. ყველა სხვა მიწოდება მოდის `bot_context: null`-ით და აქ უგულებელყოფილია. მიწოდებები არ მეორდება.

Sylvode API უარყოფს webhook-ის URL-ებს, რომლებიც კერძო ან loopback მისამართებზე მიუთითებს, თუ ჰოსტი მის `[outbound] allowed_hosts` პარამეტრში არ არის ჩამოთვლილი.

## აგენტის შერჩევის გაგება

ბოტის ამოცანისთვის სერვისი იღებს **ბოტის გასაღებს** -- `bot_context.bot_name`-ს, ან `bot_context.bot_id`-ს, როცა სახელი არ არის -- და ირჩევს პირველ შესაბამის აგენტს შემდეგი თანმიმდევრობით:

1. **იდენტობით** -- აგენტი, რომლის `id` ზუსტად ემთხვევა ბოტის გასაღებს, ან რომლის `name` მას ემთხვევა ASCII რეგისტრის გაუთვალისწინებლად
2. **ტიპით** -- პირველი აგენტი, რომლის `agent_type` ემთხვევა `bot_context.bot_agent_type`-ს
3. **მარშრუტით** -- პირველი აგენტი, რომელსაც აქვს მოვლენის შესაბამისი `[agents.route]` ცხრილი

`[agents.route]` ცხრილის მქონე აგენტი ამ ნაბიჯებიდან ნებისმიერში აირჩევა მხოლოდ მაშინ, როცა მისი მარშრუტის შეზღუდვები ემთხვევა. თუ არცერთი აგენტი არ ემთხვევა, პასუხია `{"status":"no_agent","bot_key":"...","route":{...}}`. დეტალები იხილეთ [აგენტის ტიპებში](../agents/index.md#agent-matching-logic).

## შემდეგი ნაბიჯები

- [აგენტის ტიპები](../agents/index.md) -- გაეცანით აგენტის 5-ვე ტიპს
- [შემსრულებლების ცნობარი](../agents/executors.md) -- თითოეული შემსრულებლის სიღრმისეული განხილვა
- [კონფიგურაციის ცნობარი](../configuration/index.md) -- TOML-ის სრული სქემა
