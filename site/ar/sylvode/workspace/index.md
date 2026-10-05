---
title: إدارة مساحة العمل
description: مساحات العمل هي الوحدة التنظيمية العليا في Sylvode. تعرّف على كيفية إنشاء مساحات العمل وتهيئتها وإدارتها.
---

# إدارة مساحة العمل

**مساحة العمل** هي الوحدة التنظيمية العليا في Sylvode. لكل مساحة عمل مشاريعها وأعضاؤها ووسومها ورموز البوت وwebhooks وسير العمل الخاصة بها، ويمكن للمستخدمين الانتماء إلى عدة مساحات عمل.

## إنشاء مساحة عمل

بعد تسجيل الدخول، افتح **Workspace** وأنشئ مساحة عمل بالحقول التالية:

| الحقل | مطلوب | الوصف |
|-------|----------|-------------|
| الاسم | نعم | اسم العرض (مثل "Engineering Team") |
| الـ Slug | نعم | معرّف مناسب لعناوين URL؛ تولّده واجهة الويب من الاسم |

يصبح المستخدم المُنشئ **مالك** (owner) مساحة العمل.

## بنية مساحة العمل

```mermaid
graph TB
    WS["Workspace"]
    WS --> P1["Project A<br/>(key: PROJ)"]
    WS --> P2["Project B<br/>(key: API)"]
    WS --> M["Members<br/>owner · admin · member"]
    WS --> BOT["Bot tokens<br/>(opr_ prefix)"]
    WS --> WH["Webhooks"]
    WS --> WF["Workflows"]
    WS --> LB["Labels"]

    P1 --> I1["Issues"]
    P1 --> S1["Sprints"]
    P2 --> I2["Issues"]
    P2 --> S2["Sprints"]
```

تُنشأ الوسوم لكل مساحة عمل؛ راجع [الوسوم](../issues/labels).

## صفحات مساحة العمل

تجمع واجهة الويب إدارة مساحة العمل في الصفحات التالية:

- **Projects** -- مشاريع مساحة العمل. راجع [المشاريع](./projects).
- **Members** -- إضافة مستخدمين موجودين، وتغيير الأدوار، وإزالة الأعضاء، وإدارة رموز البوت. راجع [الأعضاء](./members).
- **Webhooks** -- نقاط نهاية webhook الصادرة للتكاملات الخارجية.
- **Workflows** -- حالات سير العمل المخصصة. راجع [حالات سير العمل](../issues/workflow).
- **Connections** -- سجلات العمليات (البيانات الوصفية فقط) الخاصة ببوتات مساحة العمل.
- **Flow** -- صفحات Flow ومتصفحاته ومجموعاته (Collections) الخاصة بمساحة العمل.
- **Settings** -- إعادة تسمية مساحة العمل (يُعرض الـ slug للقراءة فقط) أو حذفها.

## الوصول عبر الـ API

```bash
# List workspaces
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces

# Get workspace details
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>
```

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| POST | `/api/v1/workspaces` | إنشاء مساحة عمل (`slug`، `name`) |
| GET | `/api/v1/workspaces` | سرد مساحات العمل |
| GET | `/api/v1/workspaces/{id}` | جلب مساحة عمل |
| PUT | `/api/v1/workspaces/{id}` | تحديث `name` أو `slug` |
| DELETE | `/api/v1/workspaces/{id}` | حذف مساحة عمل |

## Webhooks {#webhooks}

تسلّم webhooks مساحة العمل الأحداث إلى نقطة نهاية HTTP، موقّعة بـ HMAC-SHA256 في `X-Webhook-Signature: sha256=<hex>`. تُدار تحت `/api/v1/workspaces/{workspace_id}/webhooks`.

يمكن لـ webhook الاشتراك في هذه الأحداث الـ 14 تحديدًا؛ ويرفض الـ API أي اسم حدث آخر عند إنشاء webhook أو تحديثه:

| المجال | الأحداث |
|------|--------|
| المهام | `issue.created`، `issue.updated`، `issue.assigned`، `issue.deleted`، `issue.state_changed` |
| التعليقات | `comment.created`، `comment.updated`، `comment.deleted` |
| الوسوم | `label.added`، `label.removed` |
| السبرينت | `sprint.started`، `sprint.completed` |
| مهام الذكاء الاصطناعي | `ai.task_completed`، `ai.task_failed` |

تعرض صفحة **Webhooks** في واجهة الويب الأحداث `issue.created` و`issue.updated` و`comment.created`؛ استخدم الـ API للاشتراك في البقية. يُرسل كل تسليم مرة واحدة ويُسجَّل مع ترويسات الطلب وحالة الاستجابة ومحتواها؛ لا توجد إعادة محاولة تلقائية. تُسرد سجلات التسليم تحت `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries`.

يحمل كل تسليم الترويسات `Content-Type: application/json` و`User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)` و`X-Webhook-Signature` و`X-Webhook-Event` و`X-Webhook-Delivery`. تُرفض نقاط النهاية التي تُحَل إلى عناوين خاصة أو داخلية ما لم تكن مدرجة في [`[outbound]`](../configuration/#outbound-requests). [Sylvode Webhook](/ar/sylvode-webhook/) مستقبِل يوزّع هذه التسليمات على الوكلاء.

## الوصول عبر MCP

يعمل خادم MCP وأداة `sylvode` CLI ضمن مساحة العمل المحددة بـ `mcp.workspace_id` في ملف الإعدادات، ولا يعمل رمز البوت إلا في مساحة العمل الخاصة به. تعمل أدوات MCP مثل `projects.list` على تلك المساحة؛ ولا يمكن اختيارها لكل استدعاء على حدة.

## الخطوات التالية

- [المشاريع](./projects) -- إنشاء المشاريع وإدارتها في مساحة عمل
- [الأعضاء والأذونات](./members) -- الأعضاء والأدوار ورموز البوت
