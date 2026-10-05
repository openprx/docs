---
title: نظرة عامة على REST API
description: يوفّر Sylvode واجهة REST API تحت /api/v1 لمساحات العمل والمشاريع والمهام والحوكمة والنماذج وFlow وغيرها. غلاف الاستجابة ورموز الأخطاء والتقسيم إلى صفحات وفحوص السلامة.
---

# نظرة عامة على REST API

يوفّر Sylvode واجهة REST API مبنية بـ **Rust** و**Axum**. يقع كل مسار تحت `/api/v1`، بالإضافة إلى `/health` و`/ready` غير المرقّمين بإصدار. الطلبات والاستجابات بصيغة JSON، وتُصادَق الطلبات برمز وصول JWT أو برمز بوت لمساحة العمل.

## عنوان URL الأساسي

```
http://localhost:8081/api/v1
```

`8081` هو منفذ الـ API الذي ينشره مكدس compose المرفق، وهو أيضًا منفذ الاستماع الافتراضي للـ API نفسه. يمرّر nginx الخاص بالواجهة الأمامية `/api` إلى الـ API، لذا يمكن الوصول إلى الـ API نفسه خلف الواجهة الأمامية على `http://localhost:3000/api/v1`؛ وعادةً ما تكشفه عمليات النشر في بيئة الإنتاج عبر عنوان URL الخاص بالواجهة الأمامية.

## صيغة الاستجابة

تستخدم الاستجابات غلاف JSON واحدًا.

### النجاح

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

### الخطأ

```json
{
  "code": 400,
  "message": "Detailed error description"
}
```

::: warning حالة HTTP
تُبلَّغ الأخطاء داخل الغلاف. حالة HTTP لاستجابة الـ API هي `200` في حالتَي النجاح والخطأ على حد سواء، لذا تحقق من `code` بدلًا من حالة HTTP.
:::

رموز الأخطاء في الغلاف:

| الرمز | المعنى |
|------|---------|
| 400 | طلب غير صالح (خطأ في التحقق) |
| 401 | غير مصرّح (رمز مفقود أو غير صالح) |
| 403 | محظور (أذونات غير كافية) |
| 404 | غير موجود |
| 409 | تعارض (مثل بريد إلكتروني مسجّل مسبقًا) |
| 500 | خطأ داخلي أو خطأ في قاعدة البيانات |

تضيف Flow ونقاط النهاية الأحدث الأخرى إلى غلاف الخطأ سلسلة `error_code` ثابتة، وكائن `details` عند الاقتضاء.

## فئات الـ API

جميع المسارات نسبية إلى `/api/v1`:

| الفئة | المسارات | الوصف |
|----------|-------|-------------|
| [المصادقة](./authentication) | `/auth/*` | التسجيل، تسجيل الدخول، التحديث، تسجيل الخروج، المستخدم الحالي |
| الإدارة | `/admin/*` | إدارة المستخدمين والإحصاءات (مديرو النظام) |
| مساحات العمل والأعضاء | `/workspaces`، `/workspaces/{id}/members`، `/workspaces/{id}/users` | مساحات العمل، الأعضاء، البحث عن المستخدمين |
| رموز البوت | `/workspaces/{id}/bots`، `/workspaces/{id}/bot-operation-logs` | إدارة رموز البوت وسجلات العمليات |
| المشاريع | `/workspaces/{id}/projects`، `/projects/{id}` | عمليات CRUD على المشاريع، الموارد، السياق، الإضافات |
| المهام | `/projects/{id}/issues`، `/issues/{id}`، `/issues/by-identifier/{identifier}` | عمليات CRUD على المهام، التعليقات، الوسوم، الأنشطة |
| اللوحة | `/projects/{id}/board` | بيانات لوحة الكانبان |
| سير العمل | `/workspaces/{id}/workflows`، `/workflows/*`، `/workflow-states/*` | سير العمل المخصص |
| السبرينت | `/projects/{id}/sprints`، `/sprints/{id}` | عمليات CRUD على السبرينت |
| الوسوم | `/workspaces/{id}/labels`، `/labels/{id}` | عمليات CRUD على الوسوم |
| البحث | `/search` | بحث بالسلاسل الفرعية في المهام والمشاريع والتعليقات |
| الحوكمة | `/proposals/*`، `/decisions/*`، `/governance/*`، `/trust-scores/*`، `/vetoers`، `/impact-reviews/*`، `/proposal-templates/*` | مركز الحوكمة |
| الذكاء الاصطناعي | `/projects/{id}/ai-participants/*`، `/projects/{id}/ai/tasks`، `/ai/callbacks/*` | المشاركون من الذكاء الاصطناعي والمهام وردود النداء |
| النماذج | `/forms/*`، `/form-records/*`، `/form-views/*`، `/form-attachments/*` | النماذج الشاملة |
| Flow | `/workspaces/{id}/features/flow`، `/flow/*`، `/collab/*` | كائنات Flow والتعاون |
| الملفات | `/upload`، `/uploads/*` | رفع الملفات وتنزيلها |
| Webhooks | `/workspaces/{id}/webhooks/*` | عمليات CRUD على webhooks وسجلات التسليم |
| الإشعارات | `/notifications/*` | الإشعارات داخل التطبيق |

راجع [مرجع نقاط النهاية](./endpoints) لنقاط نهاية الوحدات الأساسية.

## نوع المحتوى

ترسل طلبات `POST` و`PUT` و`PATCH` الترويسة `Content-Type: application/json`، باستثناء رفع الملفات الذي يستخدم `multipart/form-data`.

## التقسيم إلى صفحات

تأخذ نقاط نهاية السرد المقسّمة إلى صفحات المعاملين `page` و`per_page`:

```bash
curl "http://localhost:8081/api/v1/projects/<id>/issues?page=1&per_page=20" \
  -H "Authorization: Bearer <token>"
```

بالنسبة للمهام، القيمة الافتراضية لـ `per_page` هي 15 وحدّها الأقصى 100.

## البحث

تطابق نقطة نهاية البحث المهام والمشاريع والتعليقات بمطابقة سلاسل فرعية غير حساسة لحالة الأحرف:

```bash
curl "http://localhost:8081/api/v1/search?q=authentication" \
  -H "Authorization: Bearer <token>"
```

## فحوص السلامة

نقطتا نهاية لا تحتاجان إلى مصادقة:

```bash
# Liveness: {"code":0,"message":"success","data":{"status":"ok","service":"api"}}
curl http://localhost:8081/health

# Readiness: pings the database
curl http://localhost:8081/ready
```

## الخطوات التالية

- [المصادقة](./authentication) -- مصادقة JWT ورموز البوت
- [مرجع نقاط النهاية](./endpoints) -- قائمة نقاط النهاية
- [خادم MCP](../mcp-server/) -- واجهة ملائمة للذكاء الاصطناعي تضم 140 أداة
