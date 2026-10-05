# نفق WSS

نفق WSS اتصال WebSocket صادر من Sylvode Webhook إلى خادم مستوى تحكم. فبدلًا من انتظار webhooks HTTP الواردة، يدفع مستوى التحكم المهام إلى الخدمة عبر الاتصال الدائم، وتشغّلها الخدمة بوكيل `cli`.

يفيد هذا عندما تعمل الخدمة خلف NAT أو جدار حماية ولا تستطيع استقبال طلبات HTTP واردة. وتستمر نقطة النهاية `POST /webhook` في العمل إلى جانب النفق.

## كيف يعمل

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

1. يفتح Sylvode Webhook اتصال WebSocket بعنوان URL الخاص بمستوى التحكم
2. يصادق باستخدام `Authorization: Bearer <auth_token>` في طلب الترقية
3. يرسل غلاف نبض (heartbeat) كل `heartbeat_secs`
4. يستقبل رسائل `task.dispatch` من مستوى التحكم
5. يؤكد استلام كل رسالة فورًا بـ `task.ack`
6. يشغّل المهمة بشكل غير متزامن بوكيل `cli`
7. يرسل `task.result` عند اكتمال التشغيل

## تفعيل النفق

يتطلب النفق **كلا الأمرين**:

1. علامة الميزة: `features.tunnel_enabled = true`
2. قسم النفق: `tunnel.enabled = true`

ويجب ألا يكون `SYLVODE_WEBHOOK_SAFE_MODE` (أو `OPENPR_WEBHOOK_SAFE_MODE` القديم) مفعّلًا. وإلا فسيعرض سجل بدء التشغيل `tunnel subsystem disabled (feature flag or safe mode)`.

يجب أيضًا تعيين `url` و`agent_id` و`auth_token` بقيم غير فارغة. إذا كان أحدها مفقودًا، تسجّل الخدمة `tunnel enabled but url is missing` (أو `agent_id` / `auth_token`) مرة واحدة عند بدء التشغيل وتعمل دون النفق؛ ولا تعيد المحاولة.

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

## صيغة غلاف الرسالة

جميع رسائل النفق إطارات نصية بصيغة JSON بهذا الغلاف:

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

| الحقل | النوع | الوصف |
|-------|------|-------------|
| `id` | سلسلة نصية (UUID v4 للرسائل الصادرة) | معرّف الرسالة |
| `type` | سلسلة نصية | نوع الرسالة (انظر أدناه) |
| `ts` | عدد صحيح | طابع زمني Unix (بالثواني) |
| `agent_id` | سلسلة نصية | `tunnel.agent_id` للرسائل الصادرة |
| `payload` | أي JSON | حمولة خاصة بالنوع |
| `sig` | سلسلة نصية (اختياري) | `sha256=<hex>` وهو HMAC-SHA256 للغلاف؛ يُحذف عندما لا يكون الغلاف موقّعًا |

## أنواع الرسائل

### الصادرة (من الخدمة إلى مستوى التحكم)

| النوع | متى | الحمولة |
|------|------|---------|
| `heartbeat` | كل `heartbeat_secs` | `{"alive": true}` |
| `task.ack` | فور استلام مهمة | `{"run_id": "...", "issue_id": "...", "status": "accepted"}` |
| `task.result` | بعد اكتمال المهمة | `{"run_id": "...", "issue_id": "...", "status": "...", "summary": "..."}` |
| `error` | عند رفض رسالة واردة | `{"reason": "invalid_json"}`، أو `{"reason": "missing_signature" or "bad_signature", "msg_id": "..."}` |

يُبلغ `task.result` عن `status` بالقيمة `success` أو `failed` أو `timeout`. ويكون `summary` هو `cli execution completed` عند النجاح، و`cli execution failed` / `cli execution timeout` في غير ذلك، و`cli disabled by feature flag or safe mode` عندما يكون `cli_enabled` معطّلًا، أو `no cli agent configured` عند عدم وجود وكيل مناسب. في `task.ack` وفي نتيجة `no cli agent configured`، يكون `issue_id` هو `issue_id` الخاص بالتوزيع (أو المعرّف الموجود في `body`) ويمكن أن يكون `null`؛ وفي كل `task.result` آخر يكون معرّف المهمة الموجود في محتوى المهمة، أو `unknown`.

### الواردة (من مستوى التحكم إلى الخدمة)

| النوع | الغرض | الحمولة |
|------|---------|---------|
| `task.dispatch` | إسناد مهمة إلى هذه الخدمة | `{"run_id": "...", "issue_id": "...", "agent": "...", "body": {...}}` |

تُتجاهل الرسائل الواردة من أي نوع آخر، والإطارات غير النصية.

## تدفق توزيع المهام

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

حقول حمولة `task.dispatch` (جميعها اختيارية):

| الحقل | النوع | الوصف |
|-------|------|-------------|
| `run_id` | سلسلة نصية | معرّف التشغيل؛ يُولَّد `run-<uuid>` عند غيابه |
| `issue_id` | سلسلة نصية | معرّف المهمة الذي يُعاد في `task.ack`؛ وعند غيابه يُقرأ من `body` كما يُقرأ العنصر النائب `{issue_id}`. أما التشغيل نفسه (الموجّه وردود النداء و`task.result`) فيقرأ معرّف المهمة دائمًا من المحتوى |
| `agent` | سلسلة نصية | معرّف وكيل `cli` المراد استخدامه. عند غيابه يُستخدم أول وكيل `cli`؛ وعند تعيينه دون وجود وكيل `cli` بذلك المعرّف، تفشل المهمة بـ `no cli agent configured` |
| `body` | كائن | الحمولة المُعطاة للوكيل لبناء الموجّه؛ وعند غيابه تُستخدم `payload` بالكامل |

يتبع التشغيل قواعد [منفّذ cli](../agents/executors.md#cli)، مع فارق واحد: عندما تكون ردود النداء مفعّلة، يُرسل رد نداء بالنتيجة لكل نتيجة.

## توقيع الغلاف بـ HMAC

عند تهيئة `tunnel.hmac_secret`، يُوقَّع كل غلاف صادر:

1. يُسلسَل الغلاف إلى JSON دون الحقل `sig`
2. يُحسب HMAC-SHA256 على تلك البايتات باستخدام السر
3. يُعيَّن التوقيع بالصيغة `sha256=<hex>` في الحقل `sig`

يُتحقق من الرسائل الواردة بهذا الترتيب:

- `require_inbound_sig = true` دون `sig`: تُرفض بغلاف `error` (`missing_signature`)
- `hmac_secret` معيَّن و`sig` مفقود أو غير مطابق: تُرفض بغلاف `error` (`bad_signature`)
- `hmac_secret` غير معيَّن: لا يُتحقق من `sig`

لذلك فإن `hmac_secret` وحده يفرض بالفعل توقيعًا صالحًا على كل رسالة واردة؛ أما `require_inbound_sig` دون `hmac_secret` فلا يتطلب إلا وجود الحقل `sig`.

```toml
[tunnel]
hmac_secret = "shared-secret-with-control-plane"
require_inbound_sig = true
```

## سلوك إعادة الاتصال

يعيد عميل النفق الاتصال تلقائيًا:

- مهلة إعادة المحاولة الأولية: `reconnect_secs` (الافتراضي: 3 ثوانٍ؛ ويُستخدم 1 على الأقل)
- التراجع: يتضاعف بعد كل محاولة
- الحد الأقصى للتراجع: `runtime.tunnel_reconnect_backoff_max_secs` (الافتراضي: 60 ثانية؛ ولا يقل أبدًا عن `reconnect_secs`)
- يعود إلى المهلة الأساسية بعد اتصال ناجح

يُسجَّل عنوان URL الذي لا يبدأ بـ `ws://` أو `wss://` كخطأ وتُعاد محاولته وفق الجدول نفسه.

## التحكم في التزامن

تُقيَّد عمليات تشغيل CLI التي تبدأ عبر النفق بـ `runtime.cli_max_concurrency`:

```toml
[runtime]
cli_max_concurrency = 2  # Allow 2 concurrent CLI tasks (default: 1)
```

تنتظر المهام التي تتجاوز الحد خانة فارغة؛ لكن `task.ack` الخاص بها يُرسل فورًا مع ذلك. لا ينطبق الحد على مهام `cli` التي تصل عبر `POST /webhook`.

## مرجع الإعدادات

| الحقل | الافتراضي | الوصف |
|-------|---------|-------------|
| `tunnel.enabled` | `false` | تفعيل النفق أو تعطيله |
| `tunnel.url` | -- | عنوان URL لـ WebSocket (`wss://` أو `ws://`)؛ مطلوب |
| `tunnel.agent_id` | -- | المعرّف الذي سجّله مستوى التحكم لهذه الخدمة؛ مطلوب، ولا قيمة افتراضية له |
| `tunnel.auth_token` | -- | رمز Bearer للمصادقة؛ مطلوب |
| `tunnel.reconnect_secs` | `3` | الفاصل الأساسي لإعادة الاتصال (يُستخدم 1 على الأقل) |
| `tunnel.heartbeat_secs` | `20` | فاصل النبض (يُستخدم 3 على الأقل) |
| `tunnel.hmac_secret` | -- | سر HMAC-SHA256 لتوقيع الأغلفة والتحقق منها |
| `tunnel.require_inbound_sig` | `false` | رفض الرسائل الواردة التي لا تحمل `sig` |

## ملاحظات أمنية

- استخدم دائمًا `wss://` في بيئة الإنتاج. تسجّل الخدمة `tunnel using insecure ws:// transport; prefer wss:// in production` عند كل محاولة اتصال عبر `ws://`.
- يُرسل `auth_token` كترويسة HTTP أثناء ترقية WebSocket؛ استخدم TLS.
- عيّن `hmac_secret` لمنع عمليات توزيع المهام المزوّرة.
