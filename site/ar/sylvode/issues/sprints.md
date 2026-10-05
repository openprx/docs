---
title: إدارة السبرينت
description: خطّط العمل وتتبّعه في تكرارات محددة زمنيًا باستخدام السبرينت في Sylvode. أنشئ السبرينت، وأسند المهام، وانقل السبرينت بين حالاته.
---

# إدارة السبرينت

السبرينت تكرارات محددة زمنيًا لتنظيم العمل وتتبعه. ينتمي كل سبرينت إلى مشروع وله اسم وتواريخ اختيارية وحالة. في واجهة الويب، يُدار السبرينت في عرض **Cycles** الخاص بالمشروع.

## إنشاء سبرينت

### عبر الـ API

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/sprints \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Sprint 1",
    "start_date": "2026-03-24",
    "end_date": "2026-04-07"
  }'
```

### عبر MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "sprints.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "name": "Sprint 1",
      "start_date": "2026-03-24",
      "end_date": "2026-04-07"
    }
  }
}
```

## حقول السبرينت

| الحقل | الاسم في الـ API | مطلوب | الوصف |
|-------|----------|----------|-------------|
| الاسم | `name` | نعم | اسم السبرينت (مثل "Sprint 1") |
| الوصف | `description` | لا | هدف السبرينت أو ملاحظات |
| تاريخ البدء | `start_date` | لا | تاريخ بدء السبرينت |
| تاريخ الانتهاء | `end_date` | لا | تاريخ انتهاء السبرينت |
| الحالة | `status` | لا | `planned` (الافتراضي) أو `active` أو `completed` أو `cancelled` |

تُعيَّن الحالة صراحةً عند إنشاء سبرينت أو تحديثه. يؤدي تغيير حالة السبرينت إلى `active` إلى إطلاق حدث webhook `sprint.started`، ويؤدي تغييرها إلى `completed` إلى إطلاق `sprint.completed`.

## إسناد المهام إلى السبرينت

عيّن `sprint_id` للمهمة:

```bash
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"sprint_id": "<sprint_uuid>"}'
```

تقبل أداتا MCP `work_items.create` و`work_items.update` الحقل `sprint_id` أيضًا.

## نقاط نهاية السبرينت

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| POST | `/api/v1/projects/{project_id}/sprints` | إنشاء سبرينت |
| GET | `/api/v1/projects/{project_id}/sprints` | سرد سبرينتات المشروع |
| PUT | `/api/v1/sprints/{id}` | تحديث سبرينت، بما في ذلك حالته |
| DELETE | `/api/v1/sprints/{id}` | حذف سبرينت |

## سير عمل تخطيط السبرينت

دورة نموذجية:

1. **أنشئ السبرينت** بتاريخَي بدء وانتهاء؛ يبدأ بالحالة `planned`.
2. **راجع قائمة الأعمال المتراكمة** وعيّن `sprint_id` للمهام المراد تضمينها.
3. **حدّد الأولويات والمُسنَد إليهم** لمهام السبرينت.
4. **ابدأ السبرينت** بتعيين حالته إلى `active`.
5. **تتبّع التقدم** على اللوحة.
6. **أكمل السبرينت** بتعيين حالته إلى `completed`.

## أدوات MCP

| الأداة | المعاملات المطلوبة | الوصف |
|------|---------------------|-------------|
| `sprints.list` | `project_id` | سرد السبرينتات في مشروع |
| `sprints.create` | `project_id`، `name` | إنشاء سبرينت؛ واختياريًا `description` و`start_date` و`end_date` و`status` |
| `sprints.update` | `sprint_id` | تحديث الاسم أو التواريخ أو الحالة |
| `sprints.delete` | `sprint_id` | حذف سبرينت |

توفر أداة CLI الأمر `sylvode sprints list --project <PROJECT>`.

## الخطوات التالية

- [حالات سير العمل](./workflow) -- حالات المهام
- [الوسوم](./labels) -- تصنيف المهام
- [نظرة عامة على المهام](./index) -- حقول المهمة
