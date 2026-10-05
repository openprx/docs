---
title: الترحيل من OpenPR
description: كان اسم Sylvode سابقًا OpenPR. تسرد هذه الصفحة كل الأسماء التي تغيّرت، والمعرّفات التي بقيت كما هي، وفترة الإيقاف التدريجي، وقواعد التعارض، وتسلسل الترقية.
---

# الترحيل من OpenPR

كان اسم Sylvode سابقًا **OpenPR**. أصبح المنتج وأداة سطر الأوامر وملفات الإعداد ومتغيرات compose ومعرّفات URI لموارد MCP وأرشيفات الإصدارات ورؤوس البروتوكول وخدمة Webhook المرافقة تحمل الآن اسم Sylvode. لا تنتقل بياناتك: تحتفظ واجهة REST API وأسماء أدوات MCP وكائنات قاعدة البيانات وواجهة ABI للإضافات بمعرّفاتها الحالية، ولا حاجة إلى إعادة تسمية قاعدة البيانات أو مجلد البيانات.

## فترة التوافق

- كل اسم قديم مذكور أدناه **يستمر في العمل طوال إصدارات 1.x** ويمر عبر مسار الشيفرة نفسه الذي يمر به اسمه الجديد.
- بدءًا من **v1.0**، يؤدي استخدام اسم قديم إلى **تحذير إيقاف** يذكر الاسم القديم وبديله وأبكر إصدار قد يُزال فيه.
- لن تُزال الأسماء القديمة **قبل v2.0**، ولن يحدث ذلك إلا بعد قرار إزالة منفصل ومعتمد.

أين يظهر التحذير:

| الاسم القديم المستخدم | التحذير |
|---|---|
| استدعاء `mcp-server` مع أمر فرعي من CLI | سطر واحد على stderr لكل عملية. يبقى الإخراج القياسي دون أي تغيير ولو بايتًا واحدًا. |
| `mcp-server serve` | لا تحذير. اسم الملف التنفيذي في شكل الخدمة تسمية خدمة ثابتة. |
| العثور على `config/openpr.toml` عبر الاكتشاف الافتراضي | سطر سجل واحد بمستوى `warn` عند بدء كل عملية. لا يظهر تحذير عند تمرير `--config <المسار القديم>` صراحةً. |
| متغير compose `OPENPR_*` أو `MCP_SERVER_PORT` | يطبع `scripts/start.sh` تنبيهًا واحدًا على stderr لكل متغير. |
| معرّف URI لمورد MCP يبدأ بـ `openpr://` | تتضمن الاستجابة `_meta.deprecation` مع `replaced_by` و`earliest_removal: "2.0"`. يبقى محتوى المورد كما هو، ولا تُرجع نقاط نهاية القوائم إلا معرّفات `sylvode://`. |

لا يغيّر التحذير رمز الخروج أبدًا، ولا يؤدي فشل طباعة التحذير إلى فشل الأمر.

## ما الذي تغيّر اسمه

### نقاط دخول المنتج

| الاسم القديم | الاسم الجديد |
|---|---|
| `mcp-server` عند استخدامه كـ CLI | `sylvode` |
| `config/openpr.toml` و`config/openpr.compose*.toml` (الاكتشاف الافتراضي) | `config/sylvode.toml` و`config/sylvode.compose*.toml` |
| `OPENPR_BIND_HOST` و`OPENPR_API_PORT` و`OPENPR_FRONTEND_PORT` و`MCP_SERVER_PORT` و`OPENPR_RUNTIME_BASE` و`OPENPR_FRONTEND_DOCKERFILE` و`OPENPR_WEBHOOK_PORT` و`OPENPR_WEBHOOK_IMAGE` و`OPENPR_WEBHOOK_CONFIG` (متغيرات compose) | `SYLVODE_BIND_HOST` و`SYLVODE_API_PORT` و`SYLVODE_FRONTEND_PORT` و`SYLVODE_MCP_PORT` و`SYLVODE_RUNTIME_BASE` و`SYLVODE_FRONTEND_DOCKERFILE` و`SYLVODE_WEBHOOK_PORT` و`SYLVODE_WEBHOOK_IMAGE` و`SYLVODE_WEBHOOK_CONFIG` |
| معرّفات URI لموارد MCP `openpr://` | `sylvode://` |
| أرشيفات الإصدارات `openpr-<target>` | `sylvode-<target>` |
| المستودع `https://github.com/openprx/openpr` | `https://github.com/openprx/sylvode` |

متغيرات compose أعلاه هي متغيرات البيئة الوحيدة المعنية: لا تقرأ `api` و`worker` و`mcp-server` أي متغير بيئة على الإطلاق، وتأخذ كل إعداداتها من ملف إعداد TOML. أما مفتاح `OPENPR_WEBHOOK_SAFE_MODE` الخاص بخدمة Webhook فليس متغير compose وليس جزءًا من إعادة التسمية هذه.

### خدمة Webhook

| الاسم القديم | الاسم الجديد |
|---|---|
| الاسم المعروض OpenPR-Webhook | Sylvode Webhook |
| الملف التنفيذي `openpr-webhook` | `sylvode-webhook` |
| الصورة `ghcr.io/openprx/openpr-webhook` | `ghcr.io/openprx/sylvode-webhook` |
| رأس التوقيع الوارد `x-openpr-signature` | `x-sylvode-signature` |

### رؤوس البروتوكول

| المجال | المعرّف الجديد | التوافق |
|---|---|---|
| رؤوس الإسناد من MCP إلى API | `X-Sylvode-MCP-Tool` و`X-Sylvode-MCP-Surface` | طوال إصدارات 1.x يرسل خادم MCP أيضًا `X-OpenPR-MCP-Tool` و`X-OpenPR-MCP-Surface` بالقيم نفسها، وتقبل API المجموعتين. |
| رؤوس الاستجابة الخاصة بعدد المرفقات | `X-Sylvode-Attachment-Count` و`X-Sylvode-Attachment-File-Count` | تُرجع API أيضًا `X-OpenPR-Attachment-Count` و`X-OpenPR-Attachment-File-Count` بالقيم نفسها. |
| `User-Agent` في طلبات Webhook الصادرة | `Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)` | يبقى الرمز القديم في جزء التعليق. راجع [تغيّر السلوك](#user-agent) أدناه. |

## ما الذي يبقى كما هو

هذه معرّفات ثابتة. لن يتغير اسمها ولا توجد خطة لإزالتها:

- بادئة REST API ‏`/api/v1` ومعرّفات المخططات الخاصة بها
- أسماء أدوات MCP ومخططات المدخلات والمخرجات الخاصة بها
- أسماء قواعد البيانات والأدوار والجداول والأعمدة وسجل الترحيلات، مثل قاعدة البيانات والدور باسم `openpr`
- واجهة ABI للإضافات: `openpr_alloc` و`openpr_invoke` و`openpr_plugin_abi_version` و`openpr-plugin-v1.wit`
- بادئة رموز البوت `opr_`
- تسميات خدمات compose ‏`api` و`worker` و`mcp-server` و`frontend`، واسم شبكة compose
- الملف التنفيذي للخدمة `mcp-server serve`

## قواعد التعارض

عندما تختلف المدخلات القديمة عن الجديدة، يرفض Sylvode التخمين:

- **وجود ملفي الإعداد معًا.** إذا وُجد `config/sylvode.toml` و`config/openpr.toml` في الوقت نفسه، يفشل بدء التشغيل. ما دمت تحتفظ بالملفين، حدّد أحدهما صراحةً باستخدام `--config <المسار>`.
- **تعارض متغيرات compose.** إذا ضُبط متغير `SYLVODE_*` ونظيره القديم بقيمتين مختلفتين، يتوقف `scripts/start.sh` بخطأ. تُقبل القيم المتساوية.
- **تعارض رؤوس الإسناد.** يُرفض الطلب الذي يحمل رأس إسناد MCP القديم والجديد بقيمتين مختلفتين.

## تغيّر السلوك: User-Agent في Webhook {#user-agent}

لا يمكن أن يحمل رأس `User-Agent` إلا قيمة واحدة، لذا لا يمكن إرساله بالاسمين معًا. ترسل طلبات Webhook الصادرة الآن:

```
User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)
```

يطابق حقل `User-Agent` المذكور داخل الحمولة الرأسَ المرسل فعليًا.

- المستقبلات التي تبحث عن `OpenPR-Webhook/1.0` **في أي موضع** من الرأس تستمر في العمل.
- المستقبلات التي تقارن الرأس **مطابقةً تامة** مع `OpenPR-Webhook/1.0`، أو تتحقق من أنه **يبدأ بـ** `OpenPR-Webhook/`، لن تتعرف عليه بعد الآن. حدّث هذه المستقبلات لتقبل `Sylvode-Webhook/` قبل ترقية الجهة المرسلة.

## تسلسل الترقية

1. خذ نسخة احتياطية من قاعدة البيانات والإعداد الحالي.
2. ثبّت الملفات الثنائية الجديدة. تستمر استدعاءات `mcp-server` الحالية وملف الإعداد القديم في العمل قبل تغيير أي اسم.
3. انسخ الإعداد القديم إلى اسم ملف Sylvode (مثلًا من `config/openpr.toml` إلى `config/sylvode.toml`)، وقارن بين الملفين، ثم احذف الملف القديم أو أرشفه قبل الاعتماد على الاكتشاف الافتراضي.
4. انقل متغيرات compose إلى أسمائها `SYLVODE_*` دون تعريف قيم متعارضة. لا حاجة إلى إعادة تسمية مجلد البيانات أو قاعدة البيانات.
5. شغّل ترحيلات قاعدة البيانات وفحوصات السلامة، ثم فعّل Flow وفق سياسة مساحة العمل الحالية لديك.

التراجع آمن: في الإصدار السابق تستمر الأسماء القديمة في العمل، ويتم تجاهل الرؤوس الجديدة.
