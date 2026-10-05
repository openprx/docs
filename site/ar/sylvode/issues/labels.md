---
title: الوسوم
description: نظّم المهام وصنّفها بوسوم ملوّنة في Sylvode. تنتمي الوسوم إلى مساحة عمل ويمكن استخدامها على مهام جميع مشاريعها.
---

# الوسوم

تصنّف الوسوم المهام وتساعد على تصفيتها. لكل وسم اسم ولون ووصف اختياري. تنتمي الوسوم إلى **مساحة عمل**: يستطيع كل مشروع في مساحة العمل استخدامها، ويُعيد سرد وسوم مشروع ما وسوم مساحة العمل التي ينتمي إليها.

## إنشاء الوسوم

### عبر الـ API

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/labels \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "bug",
    "color": "#ef4444",
    "description": "Something is not working"
  }'
```

الحقل `name` مطلوب؛ أما `color` و`description` فاختياريان.

### عبر MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "labels.create",
    "arguments": {
      "name": "bug",
      "color": "#ef4444"
    }
  }
}
```

## أمثلة على مخططات الوسوم

هذه مجرد اقتراحات؛ لا يُنشئ Sylvode أي وسوم نيابةً عنك.

### حسب النوع

| الوسم | اللون | الوصف |
|-------|-------|-------------|
| `bug` | `#ef4444` (أحمر) | شيء ما معطّل |
| `feature` | `#3b82f6` (أزرق) | طلب ميزة جديدة |
| `enhancement` | `#8b5cf6` (بنفسجي) | تحسين لميزة موجودة |
| `documentation` | `#06b6d4` (سماوي) | تحديثات التوثيق |
| `refactor` | `#f59e0b` (كهرماني) | إعادة هيكلة الشيفرة |

### حسب الأولوية

| الوسم | اللون | الوصف |
|-------|-------|-------------|
| `P0-critical` | `#dc2626` (أحمر) | بيئة الإنتاج متوقفة |
| `P1-high` | `#ea580c` (برتقالي) | ميزة رئيسية معطّلة |
| `P2-medium` | `#eab308` (أصفر) | مشكلة غير حرجة |
| `P3-low` | `#22c55e` (أخضر) | من الجيد توفرها |

## إضافة الوسوم إلى المهام

### عبر الـ API

```bash
# Add one label to an issue
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/<label_id> \
  -H "Authorization: Bearer <token>"

# Add several labels at once
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/batch \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"label_ids": ["<label_uuid>", "<label_uuid>"]}'
```

### عبر MCP

| الأداة | المعاملات المطلوبة | الوصف |
|------|---------------------|-------------|
| `work_items.add_label` | `work_item_id`، `label_id` | إضافة وسم واحد |
| `work_items.add_labels` | `work_item_id`، `label_ids` | إضافة عدة وسوم |
| `work_items.remove_label` | `work_item_id`، `label_id` | إزالة وسم |
| `work_items.list_labels` | `work_item_id` | سرد وسوم مهمة |

## نقاط نهاية الوسوم

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/labels` | إنشاء وسم |
| GET | `/api/v1/workspaces/{workspace_id}/labels` | سرد وسوم مساحة العمل |
| GET | `/api/v1/projects/{project_id}/labels` | سرد الوسوم المتاحة لمشروع |
| PUT | `/api/v1/labels/{id}` | تحديث وسم |
| DELETE | `/api/v1/labels/{id}` | حذف وسم |
| GET | `/api/v1/issues/{issue_id}/labels` | سرد وسوم مهمة |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | إضافة وسم إلى مهمة |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | إضافة عدة وسوم (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | إزالة وسم من مهمة |

## أدوات MCP لإدارة الوسوم

| الأداة | المعاملات المطلوبة | الوصف |
|------|---------------------|-------------|
| `labels.list` | -- | سرد وسوم مساحة العمل |
| `labels.list_by_project` | `project_id` | سرد الوسوم المتاحة لمشروع |
| `labels.create` | `name` | إنشاء وسم؛ `color` اختياري |
| `labels.update` | `label_id` | تحديث الاسم أو اللون أو الوصف |
| `labels.delete` | `label_id` | حذف وسم |

توفر أداة CLI الأمر `sylvode labels list [--project <PROJECT>]`.

## الخطوات التالية

- [نظرة عامة على المهام](./index) -- حقول المهمة
- [حالات سير العمل](./workflow) -- دورة حياة المهمة
- [تخطيط السبرينت](./sprints) -- تنظيم المهام الموسومة في سبرينتات
