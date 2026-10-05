# البدء السريع

يُعدّ هذا الدليل Sylvode Webhook مع وكيل واحد لتمرير webhook، ويختبره بتسليمات محاكاة، ثم يوجّه webhook من Sylvode إليه.

## الخطوة 1: إنشاء الإعدادات

أنشئ ملفًا باسم `config.toml`:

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

هذه الإعدادات:

- تستمع على `127.0.0.1:9090` (استخدم `0.0.0.0:9090` عندما يعمل Sylvode على مضيف آخر أو في حاوية)
- تتطلب توقيع HMAC-SHA256 مُنشأً بالسر `my-test-secret` (القيمة الافتراضية لـ `allow_unsigned` هي `false`)
- تمرّر مهام البوت إلى httpbin.org، الذي يردّ على كل طلب `POST` بـ `200 OK`

## الخطوة 2: تشغيل الخدمة

```bash
./target/release/sylvode-webhook config.toml
```

يُفترض أن ترى ما يلي (ستختلف الطوابع الزمنية):

```
2026-10-05T14:43:30.862567Z  INFO sylvode_webhook::app: Loaded 1 agent(s)
2026-10-05T14:43:30.863988Z  INFO sylvode_webhook::app: tunnel subsystem disabled (feature flag or safe mode)
2026-10-05T14:43:30.866171Z  INFO sylvode_webhook::app: sylvode-webhook listening on 127.0.0.1:9090
```

## الخطوة 3: إرسال حدث اختباري

وقّع حمولة اختبارية بـ HMAC-SHA256 على البايتات نفسها التي ترسلها تمامًا، ثم أرسلها:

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

الاستجابة (تُعاد في سطر واحد؛ ومنسّقة هنا):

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

`result` هو نتيجة الوكيل: بالنسبة لوكيل `webhook`، تكون `webhook: <HTTP status of the target>`، أو `webhook_error: ...` عندما يتعذر إرسال الطلب. ويعرض `route` القيم التي قرأتها الخدمة من الحمولة لاختيار الوكيل.

تسجّل الخدمة:

```
INFO sylvode_webhook::handler: Received webhook event: issue.updated
INFO sylvode_webhook::handler: Dispatching to agent: Echo Agent (webhook)
```

## الخطوة 4: اختبار الترشيح

تُؤكَّد الأحداث التي ليست مهام بوت ثم تُتجاهل:

```bash
PAYLOAD='{"event":"issue.created","data":{"issue":{"id":"1"}}}'
SIG=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "my-test-secret" | awk '{print $NF}')

curl -X POST http://127.0.0.1:9090/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Signature: sha256=$SIG" \
  -d "$PAYLOAD"
```

الاستجابة:

```json
{"reason":"not_bot_task","status":"ignored"}
```

## الخطوة 5: اختبار رفض التوقيع

يُعيد التوقيع غير الصالح الحالة HTTP `401 Unauthorized` مع محتوى فارغ:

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

يُرفض غياب ترويسة التوقيع بالطريقة نفسها، وكذلك الطلب الذي تتعارض ترويسات توقيعه فيما بينها.

## الخطوة 6: توجيه Sylvode إلى الخدمة

في Sylvode، أنشئ webhook لمساحة العمل:

- **URL**: `http://<your-host>:9090/webhook`
- **Secret**: عيّنه صراحةً إلى إحدى القيم الموجودة في `webhook_secrets` (يولّد Sylvode سرًا عشوائيًا عندما لا يُعطى أي سر)
- **Events**: أيٌّ من `issue.created` و`issue.updated` و`issue.assigned` و`issue.deleted` و`issue.state_changed` و`comment.created` و`comment.updated` و`comment.deleted` و`label.added` و`label.removed` و`sprint.started` و`sprint.completed` و`ai.task_completed` و`ai.task_failed`
- **Bot user** (`bot_user_id`): مستخدم البوت الذي يعمل هذا الـ webhook نيابةً عنه

يوقّع Sylvode API كل تسليم بـ `X-Webhook-Signature: sha256=<hex>` ويرسل أيضًا `X-Webhook-Event` و`X-Webhook-Delivery` و`User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`. ولا يملأ `bot_context` (مع `is_bot_task = true`، ومعرّف مستخدم البوت واسمه ونوع وكيله، و`trigger_reason`) إلا عندما تكون مهمة الحدث مُسندة إلى مستخدم البوت الخاص بالـ webhook، أو، في حالة `comment.created`، عندما يشير التعليق إلى ذلك المستخدم البوت. تصل جميع التسليمات الأخرى مع `bot_context: null` وتُتجاهل هنا. لا تُعاد محاولة التسليمات.

يرفض Sylvode API عناوين URL لـ webhook التي تشير إلى عناوين خاصة أو loopback ما لم يكن المضيف مدرجًا في إعداد `[outbound] allowed_hosts` الخاص به.

## فهم مطابقة الوكلاء

بالنسبة لمهمة بوت، تأخذ الخدمة **مفتاح البوت** -- `bot_context.bot_name`، أو `bot_context.bot_id` عند عدم وجود اسم -- وتختار أول وكيل مطابق، بهذا الترتيب:

1. **حسب الهوية** -- وكيل يساوي `id` الخاص به مفتاح البوت تمامًا، أو يساويه `name` الخاص به مع تجاهل حالة أحرف ASCII
2. **حسب النوع** -- أول وكيل يساوي `agent_type` الخاص به `bot_context.bot_agent_type`
3. **حسب التوجيه** -- أول وكيل لديه جدول `[agents.route]` يطابق الحدث

لا يُختار الوكيل الذي لديه جدول `[agents.route]` في أي من هذه الخطوات إلا عندما تتطابق قيود توجيهه. إذا لم يطابق أي وكيل، تكون الاستجابة `{"status":"no_agent","bot_key":"...","route":{...}}`. راجع [أنواع الوكلاء](../agents/index.md#agent-matching-logic) للتفاصيل.

## الخطوات التالية

- [أنواع الوكلاء](../agents/index.md) -- تعرّف على أنواع الوكلاء الخمسة كلها
- [مرجع المنفّذين](../agents/executors.md) -- تعمّق في كل منفّذ
- [مرجع الإعدادات](../configuration/index.md) -- مخطط TOML الكامل
