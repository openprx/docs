# WSS გვირაბი

WSS გვირაბი არის გამავალი WebSocket კავშირი Sylvode Webhook-იდან მართვის სიბრტყის სერვერამდე. შემომავალი HTTP webhook-ების ლოდინის ნაცვლად, მართვის სიბრტყე ამოცანებს სერვისს მუდმივი კავშირით უგზავნის, სერვისი კი მათ `cli` აგენტით ასრულებს.

ეს სასარგებლოა, როცა სერვისი NAT-ის ან firewall-ის უკან მუშაობს და შემომავალი HTTP მოთხოვნების მიღება არ შეუძლია. `POST /webhook` endpoint გვირაბთან ერთად მუშაობას აგრძელებს.

## როგორ მუშაობს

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

1. Sylvode Webhook ხსნის WebSocket კავშირს მართვის სიბრტყის URL-თან
2. ის ავთენტიფიცირდება `Authorization: Bearer <auth_token>`-ით upgrade მოთხოვნაზე
3. ის ყოველ `heartbeat_secs`-ში აგზავნის heartbeat კონვერტს
4. ის იღებს `task.dispatch` შეტყობინებებს მართვის სიბრტყიდან
5. ის თითოეულს მაშინვე ადასტურებს `task.ack`-ით
6. ის ამოცანას ასინქრონულად ასრულებს `cli` აგენტით
7. ის აგზავნის `task.result`-ს, როცა გაშვება სრულდება

## გვირაბის ჩართვა

გვირაბს სჭირდება **ორივე**:

1. ფუნქციის ალამი: `features.tunnel_enabled = true`
2. გვირაბის სექცია: `tunnel.enabled = true`

და `SYLVODE_WEBHOOK_SAFE_MODE` (ან ძველი `OPENPR_WEBHOOK_SAFE_MODE`) ჩართული არ უნდა იყოს. წინააღმდეგ შემთხვევაში გაშვების ჟურნალი აჩვენებს `tunnel subsystem disabled (feature flag or safe mode)`-ს.

`url`, `agent_id` და `auth_token` ასევე უნდა იყოს დაყენებული და არაცარიელი. თუ რომელიმე აკლია, სერვისი გაშვებისას ერთხელ წერს ჟურნალში `tunnel enabled but url is missing`-ს (ან `agent_id` / `auth_token`) და გვირაბის გარეშე მუშაობს; ის ხელახლა ცდას არ აკეთებს.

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

## შეტყობინების კონვერტის ფორმატი

გვირაბის ყველა შეტყობინება არის JSON ტექსტური ფრეიმი შემდეგი კონვერტით:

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

| ველი | ტიპი | აღწერა |
|-------|------|-------------|
| `id` | String (UUID v4 გამავალი შეტყობინებებისთვის) | შეტყობინების იდენტიფიკატორი |
| `type` | String | შეტყობინების ტიპი (იხილეთ ქვემოთ) |
| `ts` | Integer | Unix დროის ნიშნული (წამები) |
| `agent_id` | String | `tunnel.agent_id` გამავალი შეტყობინებებისთვის |
| `payload` | ნებისმიერი JSON | ტიპისთვის სპეციფიკური მონაცემები |
| `sig` | String (არასავალდებულო) | კონვერტის `sha256=<hex>` HMAC-SHA256; გამოტოვებულია, როცა ხელმოწერილი არ არის |

## შეტყობინებების ტიპები

### გამავალი (სერვისიდან მართვის სიბრტყისკენ)

| ტიპი | როდის | მონაცემები |
|------|------|---------|
| `heartbeat` | ყოველ `heartbeat_secs`-ში | `{"alive": true}` |
| `task.ack` | ამოცანის მიღებისთანავე | `{"run_id": "...", "issue_id": "...", "status": "accepted"}` |
| `task.result` | ამოცანის დასრულების შემდეგ | `{"run_id": "...", "issue_id": "...", "status": "...", "summary": "..."}` |
| `error` | უარყოფილ შემომავალ შეტყობინებაზე | `{"reason": "invalid_json"}`, ან `{"reason": "missing_signature" or "bad_signature", "msg_id": "..."}` |

`task.result` აღნიშნავს `status`-ს: `success`, `failed` ან `timeout`. `summary` არის `cli execution completed` წარმატებისას, `cli execution failed` / `cli execution timeout` სხვა შემთხვევებში, `cli disabled by feature flag or safe mode`, როცა `cli_enabled` გამორთულია, ან `no cli agent configured`, როცა შესაფერისი აგენტი არ არსებობს. `task.ack`-სა და `no cli agent configured` შედეგში `issue_id` არის განაწილების `issue_id` (ან `body`-ში ნაპოვნი) და შეიძლება იყოს `null`; ყველა სხვა `task.result`-ში ეს არის ამოცანის შიგთავსში ნაპოვნი issue-ის id, ან `unknown`.

### შემომავალი (მართვის სიბრტყიდან სერვისისკენ)

| ტიპი | დანიშნულება | მონაცემები |
|------|---------|---------|
| `task.dispatch` | ამოცანის მინიჭება ამ სერვისისთვის | `{"run_id": "...", "issue_id": "...", "agent": "...", "body": {...}}` |

ნებისმიერი სხვა ტიპის შემომავალი შეტყობინებები და არატექსტური ფრეიმები უგულებელყოფილია.

## ამოცანის განაწილების ნაკადი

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

`task.dispatch`-ის მონაცემების ველები (ყველა არასავალდებულოა):

| ველი | ტიპი | აღწერა |
|-------|------|-------------|
| `run_id` | String | გაშვების იდენტიფიკატორი; როცა აკლია, გენერირდება `run-<uuid>` |
| `issue_id` | String | Issue-ის ID, რომელიც `task.ack`-ში ბრუნდება; როცა აკლია, ის `body`-იდან იკითხება ისევე, როგორც `{issue_id}` ჩანაცვლების ველი. თავად გაშვება (prompt, callback-ები, `task.result`) issue-ის id-ს ყოველთვის შიგთავსიდან კითხულობს |
| `agent` | String | გამოსაყენებელი `cli` აგენტის ID. როცა აკლია, გამოიყენება პირველი `cli` აგენტი; როცა დაყენებულია, მაგრამ არცერთ `cli` აგენტს ეს ID არ აქვს, ამოცანა ჩავარდება `no cli agent configured`-ით |
| `body` | Object | აგენტისთვის prompt-ის ასაგებად გადაცემული მონაცემები; როცა აკლია, გამოიყენება მთელი `payload` |

გაშვება მიჰყვება [cli შემსრულებლის](../agents/executors.md#cli) წესებს ერთი განსხვავებით: როცა callback-ები ჩართულია, შედეგის callback ყოველი შედეგისთვის იგზავნება.

## კონვერტის HMAC ხელმოწერა

როცა `tunnel.hmac_secret` კონფიგურირებულია, ყოველი გამავალი კონვერტი ხელმოწერილია:

1. კონვერტი სერიალიზდება JSON-ად `sig` ველის გარეშე
2. ამ ბაიტებზე საიდუმლოს გამოყენებით გამოითვლება HMAC-SHA256
3. ხელმოწერა `sig` ველში იწერება როგორც `sha256=<hex>`

შემომავალი შეტყობინებები შემდეგი თანმიმდევრობით მოწმდება:

- `require_inbound_sig = true` და `sig` არ არის: უარყოფილია `error` კონვერტით (`missing_signature`)
- `hmac_secret` დაყენებულია და `sig` აკლია ან არ ემთხვევა: უარყოფილია `error` კონვერტით (`bad_signature`)
- `hmac_secret` დაყენებული არ არის: `sig` არ მოწმდება

ამრიგად, მხოლოდ `hmac_secret` უკვე მოითხოვს ვალიდურ ხელმოწერას ყოველ შემომავალ შეტყობინებაზე; `require_inbound_sig` `hmac_secret`-ის გარეშე მხოლოდ იმას მოითხოვს, რომ `sig` ველი არსებობდეს.

```toml
[tunnel]
hmac_secret = "shared-secret-with-control-plane"
require_inbound_sig = true
```

## ხელახალი დაკავშირების ქცევა

გვირაბის კლიენტი ავტომატურად აღადგენს კავშირს:

- საწყისი დაყოვნება ხელახალ ცდამდე: `reconnect_secs` (ნაგულისხმევი: 3 წამი; გამოიყენება სულ მცირე 1)
- Backoff: ყოველი ცდის შემდეგ ორმაგდება
- მაქსიმალური backoff: `runtime.tunnel_reconnect_backoff_max_secs` (ნაგულისხმევი: 60 წამი; არასოდეს ნაკლები `reconnect_secs`-ზე)
- წარმატებული დაკავშირების შემდეგ საბაზო დაყოვნებაზე ბრუნდება

URL, რომელიც არ იწყება `ws://`-ით ან `wss://`-ით, ჟურნალში შეცდომად იწერება და იმავე განრიგით ხელახლა ცდილობს.

## კონკურენტულობის კონტროლი

გვირაბით დაწყებული CLI გაშვებები შეზღუდულია `runtime.cli_max_concurrency`-ით:

```toml
[runtime]
cli_max_concurrency = 2  # Allow 2 concurrent CLI tasks (default: 1)
```

ლიმიტს გადაცილებული ამოცანები თავისუფალ სლოტს ელოდება; მათი `task.ack` მაინც მაშინვე იგზავნება. ლიმიტი არ ვრცელდება `cli` ამოცანებზე, რომლებიც `POST /webhook`-ით მოდის.

## კონფიგურაციის ცნობარი

| ველი | ნაგულისხმევი | აღწერა |
|-------|---------|-------------|
| `tunnel.enabled` | `false` | გვირაბის ჩართვა/გამორთვა |
| `tunnel.url` | -- | WebSocket URL (`wss://` ან `ws://`); სავალდებულო |
| `tunnel.agent_id` | -- | იდენტიფიკატორი, რომელიც მართვის სიბრტყემ ამ სერვისისთვის დაარეგისტრირა; სავალდებულო, ნაგულისხმევის გარეშე |
| `tunnel.auth_token` | -- | Bearer ტოკენი ავთენტიფიკაციისთვის; სავალდებულო |
| `tunnel.reconnect_secs` | `3` | ხელახალი დაკავშირების საბაზო ინტერვალი (გამოიყენება სულ მცირე 1) |
| `tunnel.heartbeat_secs` | `20` | Heartbeat-ის ინტერვალი (გამოიყენება სულ მცირე 3) |
| `tunnel.hmac_secret` | -- | HMAC-SHA256 საიდუმლო კონვერტების ხელმოწერისა და შემოწმებისთვის |
| `tunnel.require_inbound_sig` | `false` | `sig`-ის გარეშე შემომავალი შეტყობინებების უარყოფა |

## უსაფრთხოების შენიშვნები

- საწარმოო გარემოში ყოველთვის გამოიყენეთ `wss://`. სერვისი `ws://`-ით დაკავშირების ყოველ მცდელობაზე ჟურნალში წერს `tunnel using insecure ws:// transport; prefer wss:// in production`-ს.
- `auth_token` იგზავნება HTTP header-ად WebSocket upgrade-ის დროს; გამოიყენეთ TLS.
- ყალბი ამოცანების განაწილების თავიდან ასაცილებლად დააყენეთ `hmac_secret`.
