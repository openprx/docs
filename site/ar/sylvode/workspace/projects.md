---
title: إدارة المشاريع
description: تنظّم المشاريع المهام والسبرينت والنماذج والحوكمة داخل مساحة العمل. تعرّف على كيفية إنشاء المشاريع وإدارتها في Sylvode.
---

# إدارة المشاريع

يعيش **المشروع** داخل مساحة عمل ويحتوي على المهام والسبرينت والنماذج والموارد ومقترحات الحوكمة. لكل مشروع **مفتاح** (مثل `API` و`FRONT` و`OPS2`) يُستخدم بادئةً لمعرّفات مهامه.

## إنشاء مشروع

في مساحة العمل، افتح **Projects** وأنشئ مشروعًا:

| الحقل | مطلوب | الوصف | مثال |
|-------|----------|-------------|---------|
| الاسم | نعم | اسم العرض | "Backend API" |
| المفتاح | نعم | أحرف إنجليزية كبيرة وأرقام فقط | "API" |
| نوع المشروع | لا | نوع السيناريو مثل `code_project` | `code_project` |
| الوصف | لا | ملخص المشروع | "REST API and business logic" |

تجمع معرّفات المهام بين المفتاح ورقم تسلسلي خاص بكل مشروع: `API-1` و`API-2` وهكذا.

يمكن أيضًا إنشاء مشروع من قالب سيناريو (`scenario_template_key`)، فيثبّت سير العمل والنماذج والموارد الخاصة به؛ ويسرد `GET /api/v1/scenario-templates` هذه القوالب.

## عروض المشروع

توفر واجهة الويب العروض التالية لكل مشروع:

- **Issues** -- عرض القائمة مع المرشحات والبحث.
- **Board** -- عرض الكانبان مع عمود واحد لكل حالة من حالات سير العمل.
- **Cycles** -- تخطيط السبرينت. راجع [السبرينت](../issues/sprints).
- **Forms** -- نماذج الأعمال الشاملة وسجلاتها.

## مرجع الـ API

```bash
# List projects in a workspace
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects

# Create a project
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/projects \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"name": "Backend API", "key": "API"}'

# Get a project
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/projects/<project_id>
```

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/projects` | إنشاء مشروع (`key`، `name`؛ واختياريًا `description` و`type_key` و`type_settings` و`scenario_template_key`) |
| GET | `/api/v1/workspaces/{workspace_id}/projects` | سرد المشاريع |
| GET | `/api/v1/projects/{id}` | جلب مشروع |
| PUT | `/api/v1/projects/{id}` | تحديث مشروع |
| DELETE | `/api/v1/projects/{id}` | حذف مشروع |
| GET | `/api/v1/export/project/{id}` | تصدير مشروع |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | استيراد مشروع |

## أدوات MCP

| الأداة | المعاملات المطلوبة | الوصف |
|------|---------------------|-------------|
| `projects.list` | -- | سرد مشاريع مساحة عمل البوت |
| `projects.get` | `project_id` | جلب تفاصيل المشروع |
| `projects.create` | `key`، `name` | إنشاء مشروع |
| `projects.update` | `project_id` | تحديث الاسم أو المفتاح أو الوصف أو النوع |
| `projects.delete` | `project_id` | حذف مشروع |

توفر أداة `sylvode` CLI الأوامر `projects list` و`projects get <ID>` و`projects create --key <KEY> --name <NAME>`؛ راجع [CLI](../cli/).

## الخطوات التالية

- [المهام](../issues/) -- إنشاء المهام وإدارتها في المشاريع
- [الأعضاء](./members) -- أدوار مساحة العمل
