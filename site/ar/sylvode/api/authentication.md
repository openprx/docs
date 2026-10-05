---
title: المصادقة
description: يستخدم Sylvode رموز وصول وتحديث JWT للمستخدمين، ورموز بوت على مستوى مساحة العمل لمساعدي الذكاء الاصطناعي وخادم MCP وأداة CLI. التسجيل وتسجيل الدخول والتحديث وتسجيل الخروج ورموز البوت.
---

# المصادقة

يستخدم Sylvode **رموز وصول وتحديث JWT** للمستخدمين، و**رموز البوت** لمساعدي الذكاء الاصطناعي وخادم MCP وأداة `sylvode` CLI وغيرها من أدوات الأتمتة.

## مصادقة المستخدم (JWT)

### التسجيل

يأخذ `POST /api/v1/auth/register` الحقول `email` و`name` و`password` (8 أحرف على الأقل):

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "name": "Jane Doe",
    "password": "SecurePassword123"
  }'
```

الاستجابة:

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "name": "Jane Doe",
      "role": "admin"
    },
    "tokens": {
      "access_token": "eyJ...",
      "refresh_token": "eyJ...",
      "token_type": "Bearer",
      "access_expires_in": 1296000,
      "refresh_expires_in": 1728000
    }
  }
}
```

تعيّن الاستجابة أيضًا رمزَي الوصول والتحديث كملفات تعريف ارتباط (cookies).

::: tip من يستطيع التسجيل
ما دامت قاعدة البيانات خالية من المستخدمين، يكون التسجيل مفتوحًا ويحصل الحساب الجديد على دور النظام `admin`. بعد ذلك، يجب أن يحمل الطلب رمز وصول لمدير نظام، ويحصل الحساب الجديد على الدور `user`. لا تحتوي واجهة الويب على صفحة تسجيل؛ يُنشئ المديرون الحسابات ضمن **Admin → Users**.
:::

### تسجيل الدخول

```bash
curl -X POST http://localhost:8081/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePassword123"
  }'
```

للاستجابة البنية نفسها التي لاستجابة التسجيل: `user` مع `role` الخاص به، و`tokens`. لا يستطيع مستخدمو البوت تسجيل الدخول.

### استخدام رمز الوصول

أرسل رمز الوصول في ترويسة `Authorization`:

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/workspaces
```

### تحديث الرمز

عند انتهاء صلاحية رمز الوصول، استخدم رمز التحديث للحصول على زوج جديد. يمكن إرسال رمز التحديث في محتوى الطلب، أو من المتصفح كملف تعريف الارتباط `refresh_token`:

```bash
curl -X POST http://localhost:8081/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "eyJ..."}'
```

### المستخدم الحالي

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/auth/me
```

يُعيد المستخدم الحالي، بما في ذلك `role` (`admin` أو `user`).

## إعدادات الرموز

يُعيَّن توقيع الرموز ومدد صلاحيتها في القسم `[auth]` من ملف الإعدادات، وليس في متغيرات البيئة:

| المفتاح | الافتراضي | الوصف |
|-----|---------|-------------|
| `jwt_secret` | لا يوجد؛ **مطلوب** | يوقّع كل رمز وصول وتحديث. 16 حرفًا على الأقل؛ ويوصى بـ 64 حرفًا ست عشريًا |
| `access_ttl_seconds` | `1296000` (15 يومًا) | مدة صلاحية رمز الوصول |
| `refresh_ttl_seconds` | `1728000` (20 يومًا) | مدة صلاحية رمز التحديث |

```toml
[auth]
jwt_secret = "<output of openssl rand -hex 32>"
access_ttl_seconds = 86400
refresh_ttl_seconds = 1728000
```

::: danger أمان بيئة الإنتاج
أنشئ `jwt_secret` باستخدام `openssl rand -hex 32` واحتفظ به سرًا. يؤدي تدويره إلى إبطال كل رمز صادر. تُرفض القيم النائبة عند بدء التشغيل.
:::

## مصادقة رمز البوت

تصادق رموز البوت مساعدي الذكاء الاصطناعي والأدوات المؤتمتة. تنتمي إلى مساحة عمل واحدة وتستخدم البادئة `opr_`.

### إنشاء رموز البوت

يُنشئ مالكو مساحة العمل ومديروها رموز البوت في واجهة الويب (**Workspace → Members**) أو عبر الـ API:

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "rest"}'
```

تحتوي الاستجابة على `token` الخام مرة واحدة.

### استخدام رموز البوت

تُرسل رموز البوت كما تُرسل رموز الوصول:

```bash
curl -H "Authorization: Bearer opr_abc123..." \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

### خصائص رمز البوت

| الخاصية | الوصف |
|----------|-------------|
| البادئة | `opr_` |
| النطاق | مساحة عمل واحدة |
| الأذونات | `read` (طرق HTTP الآمنة؛ الافتراضي)، `write` (يضيف الطرق غير الآمنة)، `admin` (يُحتسب أيضًا مديرًا لمساحة العمل) |
| سطح النقل | `rest` (الافتراضي) أو `mcp_http` أو `mcp_sse` أو `mcp_stdio` أو `cli` أو `cli_tools_call`؛ ويُرفض الرمز على أي بروتوكول نقل آخر |
| انتهاء الصلاحية | `expires_at` اختياري |
| الهوية | يُنشئ مستخدم بوت؛ وتُسجَّل الإجراءات باسم ذلك البوت |

تستخدم الرموز المُنشأة في واجهة الويب السطح `rest`. لخادم MCP وأداة CLI، راجع [رموز البوت](../workspace/members#bot-tokens).

## ملخص نقاط نهاية المصادقة

| نقطة النهاية | الطريقة | الوصف |
|----------|--------|-------------|
| `/api/v1/auth/register` | POST | إنشاء حساب؛ مفتوح ما دام لا يوجد أي مستخدم، وبعدها يتطلب رمز مدير نظام |
| `/api/v1/auth/login` | POST | تسجيل الدخول والحصول على الرموز |
| `/api/v1/auth/refresh` | POST | تحديث زوج الرموز |
| `/api/v1/auth/logout` | POST | تسجيل الخروج |
| `/api/v1/auth/me` | GET | المستخدم الحالي |
| `/api/v1/auth/me/profile` | PUT | تحديث الاسم والبريد الإلكتروني والصورة الرمزية |
| `/api/v1/auth/me/password` | PUT | تغيير كلمة المرور |
| `/api/v1/auth/me/preferences` | GET، PUT | تفضيلات الإشعارات |

## الخطوات التالية

- [مرجع نقاط النهاية](./endpoints) -- قائمة نقاط النهاية
- [خادم MCP](../mcp-server/) -- رموز البوت مع MCP
- [الأعضاء والأذونات](../workspace/members) -- الأدوار
