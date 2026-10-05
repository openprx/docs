---
title: المهام والتتبع
description: المهام (عناصر العمل) في Sylvode هي وحدة العمل الأساسية. تتبّع المهام والأخطاء والميزات بالحالات والأولويات والمُسنَد إليهم والسبرينت والوسوم والتعليقات.
---

# المهام والتتبع

المهام، وتسمى أيضًا عناصر العمل، هي وحدة العمل الأساسية في Sylvode. تمثّل المهام والأخطاء والميزات أو أي جزء آخر من العمل قابل للتتبع داخل مشروع.

## حقول المهمة

| الحقل | الاسم في الـ API | مطلوب | الوصف |
|-------|----------|----------|-------------|
| العنوان | `title` | نعم | وصف قصير للعمل |
| الوصف | `description` | لا | وصف أطول |
| الحالة | `state` | لا | حالة من سير العمل الفعلي للمشروع (راجع [سير العمل](./workflow))؛ القيمة الافتراضية هي الحالة الافتراضية للمشروع |
| الأولوية | `priority` | لا | `low` أو `medium` أو `high` أو `urgent`؛ القيمة الافتراضية `medium` |
| المُسنَد إليه | `assignee_id` | لا | المستخدم المسؤول عن المهمة، بشريًا كان أو بوتًا |
| السبرينت | `sprint_id` | لا | السبرينت الذي تنتمي إليه المهمة |
| تاريخ الاستحقاق | `due_at` | لا | تاريخ الإنجاز المستهدف |
| الوسوم | -- | لا | تُضاف عبر نقاط نهاية الوسوم (راجع [الوسوم](./labels)) |

## معرّفات المهام

لكل مهمة معرّف مقروء للبشر يتكون من مفتاح المشروع ورقم تسلسلي خاص بكل مشروع:

```
API-1, API-2, API-3, ...
FRONT-1, FRONT-2, ...
```

يبحث `GET /api/v1/issues/by-identifier/{identifier}` وأداة MCP `work_items.get_by_identifier` عن مهمة بمعرّفها.

## إنشاء المهام

### عبر واجهة الويب

1. افتح عرض **Issues** الخاص بمشروعك.
2. أنشئ مهمة واملأ العنوان والحقول الاختيارية.
3. احفظ.

### عبر REST API

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Implement user settings page",
    "description": "Add a settings page where users can update their profile.",
    "state": "todo",
    "priority": "medium",
    "assignee_id": "<user_uuid>"
  }'
```

### عبر MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Implement user settings page",
      "state": "todo",
      "priority": "medium"
    }
  }
}
```

### عبر CLI

```bash
sylvode work-items create --project <project_uuid> --title "Implement user settings page" --state todo
```

## التعليقات

```bash
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"content": "Fixed in commit abc123. Ready for review."}'
```

يمكن أن تحمل التعليقات `mentions` (معرّفات UUID للمستخدمين). وهي متاحة أيضًا عبر أدوات MCP `comments.create` و`comments.list` و`comments.delete`، وعبر `sylvode comments list|create`.

## خلاصة النشاط

تُسجَّل التغييرات في خلاصات النشاط، ويمكن قراءتها لكل مهمة ولكل مشروع ولكل مساحة عمل:

| نقطة النهاية | النطاق |
|----------|-------|
| `GET /api/v1/issues/{issue_id}/activities` | مهمة واحدة |
| `GET /api/v1/projects/{project_id}/activities` | مشروع واحد |
| `GET /api/v1/workspaces/{workspace_id}/activities` | مساحة عمل واحدة |

## رفع الملفات

يقبل `POST /api/v1/upload` البيانات بصيغة `multipart/form-data` مع حقل `file`، بحجم يصل إلى 50 MB:

```bash
curl -X POST http://localhost:8081/api/v1/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@screenshot.png"
```

أو عبر MCP، مع ترميز المحتوى بـ base64:

```json
{
  "method": "tools/call",
  "params": {
    "name": "files.upload",
    "arguments": {
      "filename": "screenshot.png",
      "content_base64": "<base64_encoded_content>"
    }
  }
}
```

الامتدادات المقبولة: `png` و`jpg` و`jpeg` و`gif` و`webp` و`mp4` و`webm` و`mov` و`avi` و`zip` و`gz` و`tar.gz` و`log` و`txt` و`pdf` و`json` و`csv` و`xml`. تقبل أدوات MCP `work_items.create` و`work_items.update` و`comments.create` الوسيط `attachments`.

## البحث

يطابق `GET /api/v1/search` المهام (العنوان والوصف) والمشاريع (الاسم والمفتاح والوصف) والتعليقات بمطابقة سلاسل فرعية غير حساسة لحالة الأحرف:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/search?q=authentication&type=issue&limit=20"
```

قيمة `type` هي `issue` أو `project` أو `comment` (الثلاثة جميعًا عند حذفه)، والقيمة الافتراضية لـ `limit` هي 50 بحد أقصى 100. تستخدم أداة MCP `search.all` والأمر `sylvode search <QUERY>` البحث نفسه؛ أما `work_items.search` فيبحث في عناصر العمل عبر المشاريع التي يستطيع المستدعي الوصول إليها.

## أدوات MCP

| الأداة | المعاملات المطلوبة | الوصف |
|------|---------------------|-------------|
| `work_items.list` | `project_id` | سرد المهام في مشروع، مع المرشحات والتقسيم إلى صفحات |
| `work_items.get` | `work_item_id` | جلب مهمة بمعرّف UUID |
| `work_items.get_by_identifier` | `identifier` | جلب مهمة بالمعرّف (مثل `API-42`) |
| `work_items.create` | `project_id`، `title` | إنشاء مهمة |
| `work_items.update` | `work_item_id` | تحديث مهمة |
| `work_items.delete` | `work_item_id` | حذف مهمة |
| `work_items.search` | `query` | البحث في المهام |
| `comments.create` | `work_item_id`، `content` | إضافة تعليق |
| `comments.list` | `work_item_id` | سرد التعليقات |
| `comments.delete` | `comment_id` | حذف تعليق |
| `files.upload` | `filename`، `content_base64` | رفع ملف |

## الخطوات التالية

- [حالات سير العمل](./workflow) -- دورة حياة المهمة
- [تخطيط السبرينت](./sprints) -- تنظيم المهام في سبرينتات
- [الوسوم](./labels) -- تصنيف المهام
