---
title: حالات سير العمل
description: تتبع المهام في Sylvode سير عمل. تعرّف على الحالات المدمجة وسير العمل المخصص وكيفية تحديد سير العمل الفعلي ولوحة الكانبان.
---

# حالات سير العمل

لكل مهمة في Sylvode **حالة** تمثّل موقعها في سير العمل. تعرض لوحة الكانبان عمودًا واحدًا لكل حالة.

يأتي Sylvode مع سير عمل نظام مدمج من أربع حالات ويدعم سير العمل المخصص. يُحدَّد سير العمل المطبَّق على مشروع -- أي **سير العمل الفعلي** -- من المشروع، ثم من مساحة العمل، ثم من الافتراضي للنظام.

## الحالات المدمجة

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> DN["Done"]
```

| الحالة | المفتاح | الفئة | ابتدائية | نهائية |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `active` | نعم | لا |
| Todo | `todo` | `active` | لا | لا |
| In Progress | `in_progress` | `active` | لا | لا |
| Done | `done` | `done` | لا | نعم |

لا يمكن تعديل سير العمل الافتراضي للنظام. أنشئ سير عمل مخصصًا لتغيير الحالات. تُعيَّن فئته `done` بواسطة الترحيل الذي يُنشئه؛ أما الحالات التي تُنشئها أنت فتختار من الفئات المدرجة تحت [سير العمل المخصص](#custom-workflows).

## تغييرات الحالة

يتحقق الـ API فقط من أن الحالة الجديدة تنتمي إلى سير العمل الفعلي للمشروع؛ ولا يقيّد أي حالة يمكن أن تلي أي حالة أخرى. يمكن تعيين أي حالة انطلاقًا من أي حالة أخرى.

إذا أُرسلت حالة ليست جزءًا من سير العمل الفعلي، يُرفض الطلب بغلاف خطأ قيمة `code` فيه `400` وتسرد رسالته الحالات المسموح بها (`state must be one of: ...`).

## سير العمل المخصص {#custom-workflows}

يُحدَّد سير العمل الفعلي للمشروع بهذا الترتيب:

```
Project workflow  >  Workspace workflow  >  System default
```

يُنشأ سير العمل لكل مساحة عمل ويُسنَد إلى المشاريع؛ ولا توجد في REST API نقطة نهاية تُسند سير عمل إلى مساحة عمل كاملة. يُخزَّن سير العمل المخصص في الجدولين `workflows` و`workflow_states` (الترحيل `0024_workflow_config.sql`).

لكل حالة الخصائص التالية:

| الحقل | النوع | الوصف |
|-------|------|-------------|
| `key` | string | معرّف مقروء آليًا (مثل `in_review`)، فريد داخل سير العمل |
| `display_name` | string | اسم مقروء للبشر (مثل "In Review") |
| `category` | string | `unstarted` أو `active` أو `completed` أو `cancelled` (الافتراضي `active`) |
| `position` | integer | ترتيب العرض، فريد داخل سير العمل |
| `color` | string | لون شارة الحالة |
| `is_initial` | boolean | ما إذا كانت هذه هي الحالة الافتراضية للمهام الجديدة |
| `is_terminal` | boolean | ما إذا كانت هذه الحالة تمثّل الإنجاز |

### إنشاء سير عمل مخصص عبر الـ API

**الخطوة 1 -- أنشئ سير عمل في مساحة العمل:**

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/workflows \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Engineering Flow",
    "description": "Adds review and QA states"
  }'
```

**الخطوة 2 -- أضف حالات إلى سير العمل:**

```bash
curl -X POST http://localhost:8081/api/v1/workflows/<workflow_id>/states \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "key": "in_review",
    "display_name": "In Review",
    "category": "active",
    "position": 4,
    "color": "#f59e0b",
    "is_initial": false,
    "is_terminal": false
  }'
```

**الخطوة 3 -- أسند سير العمل إلى مشروع:**

```bash
curl -X PUT http://localhost:8081/api/v1/projects/<project_id>/workflow \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"workflow_id": "<workflow_id>"}'
```

يؤدي إرسال `"workflow_id": null` إلى إزالة سير العمل الخاص بالمشروع، فيُطبَّق سير عمل مساحة العمل أو النظام مجددًا.

### نقاط نهاية سير العمل

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/workflows` | إنشاء سير عمل (`name`، و`description` اختياريًا) |
| GET | `/api/v1/workspaces/{workspace_id}/workflows` | سرد مسارات سير العمل |
| GET / PUT / DELETE | `/api/v1/workflows/{workflow_id}` | قراءة سير عمل أو تحديثه أو حذفه |
| GET / POST | `/api/v1/workflows/{workflow_id}/states` | سرد الحالات أو إضافتها |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | إعادة ترتيب الحالات (`state_ids`) |
| PUT / DELETE | `/api/v1/workflow-states/{state_id}` | تحديث حالة أو حذفها |
| PUT | `/api/v1/projects/{project_id}/workflow` | إسناد سير عمل إلى مشروع (`workflow_id`) |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | قراءة سير العمل الفعلي للمشروع |

تدير واجهة الويب مسارات سير العمل ضمن **Workspace → Workflows**.

### مثال: سير عمل هندسي من 6 حالات

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> IR["In Review"]
    IR --> QA["QA"]
    QA --> DN["Done"]
```

| الحالة | المفتاح | الفئة | ابتدائية | نهائية |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `unstarted` | نعم | لا |
| Todo | `todo` | `unstarted` | لا | لا |
| In Progress | `in_progress` | `active` | لا | لا |
| In Review | `in_review` | `active` | لا | لا |
| QA | `qa` | `active` | لا | لا |
| Done | `done` | `completed` | لا | نعم |

## لوحة الكانبان

يعرض عرض **Board** الخاص بالمشروع المهام كبطاقات في عمود واحد لكل حالة من حالات سير العمل الفعلي، بترتيب الحالات. يُعيد `GET /api/v1/projects/{project_id}/board` بيانات اللوحة.

## تحديث الحالة عبر الـ API

```bash
# Move an issue to "in_progress"
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"state": "in_progress"}'
```

## تحديث الحالة عبر MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.update",
    "arguments": {
      "work_item_id": "<issue_uuid>",
      "state": "in_progress"
    }
  }
}
```

## مستويات الأولوية

| الأولوية | القيمة |
|----------|-------|
| منخفضة | `low` |
| متوسطة | `medium` (الافتراضي) |
| عالية | `high` |
| عاجلة | `urgent` |

## الخطوات التالية

- [تخطيط السبرينت](./sprints) -- تنظيم المهام في سبرينتات
- [الوسوم](./labels) -- تصنيف المهام
- [نظرة عامة على المهام](./index) -- حقول المهمة
