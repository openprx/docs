---
title: مرجع نقاط نهاية الـ API
description: مرجع لنقاط النهاية الأساسية في REST API الخاصة بـ Sylvode تحت /api/v1 -- المصادقة ومساحات العمل والأعضاء ورموز البوت والمشاريع والمهام والتعليقات والوسوم والسبرينت وسير العمل والحوكمة والذكاء الاصطناعي ورفع الملفات وwebhooks والبحث والإدارة.
---

# مرجع نقاط نهاية الـ API

تسرد هذه الصفحة نقاط نهاية الوحدات الأساسية. تقع جميع المسارات تحت `/api/v1` ما لم يُذكر خلاف ذلك، وتتطلب جميعها مصادقة باستثناء ما هو مُشار إليه. للنماذج وFlow والإضافات وأنواع المشاريع وقوالب السيناريوهات نقاط نهاية إضافية غير مدرجة هنا؛ ويسجّل `apps/api/src/main.rs` كل مسار.

تُكتب معاملات المسار بالصيغة `{name}`.

## المصادقة

| الطريقة | نقطة النهاية | الوصف | المصادقة |
|--------|----------|-------------|------|
| POST | `/api/v1/auth/register` | إنشاء حساب؛ مفتوح فقط ما دام لا يوجد أي مستخدم | رمز مدير بعد الحساب الأول |
| POST | `/api/v1/auth/login` | تسجيل الدخول واستلام الرموز | لا |
| POST | `/api/v1/auth/refresh` | تحديث زوج الرموز | لا (رمز التحديث) |
| POST | `/api/v1/auth/logout` | تسجيل الخروج | -- |
| GET | `/api/v1/auth/me` | المستخدم الحالي | نعم |
| PUT | `/api/v1/auth/me/profile` | تحديث الملف الشخصي | نعم |
| PUT | `/api/v1/auth/me/password` | تغيير كلمة المرور | نعم |
| GET، PUT | `/api/v1/auth/me/preferences` | تفضيلات الإشعارات | نعم |

## مساحات العمل

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/workspaces` | سرد مساحات عمل المستخدم |
| POST | `/api/v1/workspaces` | إنشاء مساحة عمل (`slug`، `name`) |
| GET | `/api/v1/workspaces/{id}` | جلب مساحة عمل |
| PUT | `/api/v1/workspaces/{id}` | تحديث مساحة عمل |
| DELETE | `/api/v1/workspaces/{id}` | حذف مساحة عمل |
| GET | `/api/v1/workspaces/{workspace_id}/activities` | خلاصة نشاط مساحة العمل |

## أعضاء مساحة العمل

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | سرد الأعضاء |
| POST | `/api/v1/workspaces/{workspace_id}/members` | إضافة عضو (`user_id`، `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | تغيير دور عضو |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | إزالة عضو |
| GET | `/api/v1/workspaces/{workspace_id}/users` | البحث عن مستخدمين لإضافتهم |

## رموز البوت

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/bots` | سرد رموز البوت |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | إنشاء رمز بوت |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | إلغاء رمز بوت |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | سجلات عمليات البوت |

## المشاريع

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/projects` | سرد المشاريع |
| POST | `/api/v1/workspaces/{workspace_id}/projects` | إنشاء مشروع |
| GET | `/api/v1/projects/{id}` | جلب مشروع |
| PUT | `/api/v1/projects/{id}` | تحديث مشروع |
| DELETE | `/api/v1/projects/{id}` | حذف مشروع |
| GET | `/api/v1/projects/{project_id}/activities` | خلاصة نشاط المشروع |
| GET | `/api/v1/projects/{project_id}/board` | بيانات لوحة الكانبان |
| GET | `/api/v1/export/project/{id}` | تصدير مشروع |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | استيراد مشروع |

## المهام (عناصر العمل)

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/issues` | سرد المهام (`page`، `per_page`، `state`، `assignee_id`، `priority`، `label_ids`، `sort_by`، `sort_order`) |
| POST | `/api/v1/projects/{project_id}/issues` | إنشاء مهمة |
| GET | `/api/v1/issues/{id}` | جلب مهمة بمعرّف UUID |
| GET | `/api/v1/issues/by-identifier/{identifier}` | جلب مهمة بالمعرّف، مثل `API-42` |
| PUT | `/api/v1/issues/{id}` | تحديث مهمة |
| DELETE | `/api/v1/issues/{id}` | حذف مهمة |
| GET | `/api/v1/issues/{issue_id}/activities` | خلاصة نشاط المهمة |
| GET | `/api/v1/my/issues` | مهام المستخدم الحالي |

### حقول المهمة (الإنشاء/التحديث)

```json
{
  "title": "string (required on create)",
  "description": "string",
  "state": "a state key of the project's effective workflow",
  "priority": "low | medium | high | urgent",
  "assignee_id": "uuid",
  "sprint_id": "uuid",
  "due_at": "date-time"
}
```

## التعليقات

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/issues/{issue_id}/comments` | سرد التعليقات على مهمة |
| POST | `/api/v1/issues/{issue_id}/comments` | إنشاء تعليق (`content`، و`mentions` اختياريًا) |
| PUT | `/api/v1/comments/{id}` | تحديث تعليق |
| DELETE | `/api/v1/comments/{id}` | حذف تعليق |

## الوسوم

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/labels` | سرد وسوم مساحة العمل |
| POST | `/api/v1/workspaces/{workspace_id}/labels` | إنشاء وسم |
| GET | `/api/v1/projects/{project_id}/labels` | الوسوم المتاحة لمشروع |
| PUT | `/api/v1/labels/{id}` | تحديث وسم |
| DELETE | `/api/v1/labels/{id}` | حذف وسم |
| GET | `/api/v1/issues/{issue_id}/labels` | سرد وسوم مهمة |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | إضافة وسم إلى مهمة |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | إضافة عدة وسوم (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | إزالة وسم من مهمة |

## السبرينت

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/sprints` | سرد السبرينتات |
| POST | `/api/v1/projects/{project_id}/sprints` | إنشاء سبرينت |
| PUT | `/api/v1/sprints/{id}` | تحديث سبرينت |
| DELETE | `/api/v1/sprints/{id}` | حذف سبرينت |

## سير العمل

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET، POST | `/api/v1/workspaces/{workspace_id}/workflows` | سرد مسارات سير العمل أو إنشاؤها |
| GET، PUT، DELETE | `/api/v1/workflows/{workflow_id}` | قراءة سير عمل أو تحديثه أو حذفه |
| GET، POST | `/api/v1/workflows/{workflow_id}/states` | سرد الحالات أو إضافتها |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | إعادة ترتيب الحالات |
| PUT، DELETE | `/api/v1/workflow-states/{state_id}` | تحديث حالة أو حذفها |
| PUT | `/api/v1/projects/{project_id}/workflow` | إسناد سير عمل إلى مشروع |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | سير العمل الفعلي للمشروع |

## المقترحات

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/proposals` | سرد المقترحات (`status`، `proposal_type`، `domain`، `page`، `per_page`، `sort`) |
| POST | `/api/v1/proposals` | إنشاء مقترح |
| GET، PATCH، DELETE | `/api/v1/proposals/{id}` | قراءة مقترح أو تحديثه أو حذفه (التحديث والحذف فقط في الحالة `draft`) |
| POST | `/api/v1/proposals/{id}/submit` | تقديم مسودة (الكاتب) |
| POST | `/api/v1/proposals/{id}/start-voting` | بدء التصويت (الكاتب) |
| POST | `/api/v1/proposals/{id}/archive` | الأرشفة (الكاتب أو مدير) |
| GET، POST | `/api/v1/proposals/{id}/votes` | سرد الأصوات أو الإدلاء بصوت (`choice`، `reason`) |
| DELETE | `/api/v1/proposals/{id}/votes/mine` | سحب صوتك |
| GET، POST | `/api/v1/proposals/{id}/comments` | سرد تعليقات المقترح أو إضافتها |
| GET، POST | `/api/v1/proposals/{id}/issues` | سرد المهام أو ربطها |
| DELETE | `/api/v1/proposals/{proposal_id}/issues/{issue_id}` | إلغاء ربط مهمة |
| GET | `/api/v1/proposals/{id}/decision` | قرار المقترح |
| GET | `/api/v1/proposals/{id}/timeline`، `/api/v1/proposals/{id}/chain` | الخط الزمني والسلسلة |

## النقض

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET، POST، DELETE | `/api/v1/proposals/{id}/veto` | قراءة نقض أو ممارسته أو سحبه |
| POST | `/api/v1/proposals/{id}/veto/escalation` | تصعيد نقض (كاتب المقترح) |
| POST | `/api/v1/proposals/{id}/veto/escalation/vote` | التصويت على تصعيد (`overturn`) |
| GET، POST، DELETE | `/api/v1/vetoers` | سرد أصحاب حق النقض أو منح الحق أو سحبه |

## الحوكمة والقرارات

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET، PUT | `/api/v1/governance/config` | إعدادات الحوكمة لكل مشروع (`project_id`) |
| GET | `/api/v1/governance/audit-logs` | سجلات تدقيق الحوكمة |
| GET | `/api/v1/decisions` | سرد القرارات |
| GET | `/api/v1/decisions/{id}` | جلب قرار |
| GET | `/api/v1/decisions/analytics` | تحليلات القرارات |
| GET، POST، PATCH، DELETE | `/api/v1/proposals/{id}/impact-review` | مراجعة تأثير مقترح |
| GET | `/api/v1/impact-reviews` | سرد مراجعات التأثير |
| GET، POST، PUT، DELETE | `/api/v1/proposal-templates`، `/api/v1/proposal-templates/{id}` | قوالب المقترحات |

## درجات الثقة

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/trust-scores` | سرد درجات الثقة |
| GET | `/api/v1/trust-scores/{user_id}` | درجات ثقة مستخدم |
| GET | `/api/v1/trust-scores/{user_id}/history` | سجل درجات مستخدم |
| GET | `/api/v1/trust-scores/{user_id}/{domain}` | درجة مستخدم في مجال واحد |
| GET، POST | `/api/v1/trust-scores/appeals` | سرد الاستئنافات أو تقديمها (`log_id`، `reason`) |
| GET، PATCH، DELETE | `/api/v1/trust-scores/appeals/{id}` | قراءة استئناف أو مراجعته أو حذفه |

## المشاركون من الذكاء الاصطناعي ومهامه

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET، POST | `/api/v1/projects/{project_id}/ai-participants` | سرد المشاركين من الذكاء الاصطناعي أو تسجيلهم |
| GET، PATCH، DELETE | `/api/v1/projects/{project_id}/ai-participants/{id}` | قراءة مشارك من الذكاء الاصطناعي أو تحديثه أو إزالته |
| GET | `/api/v1/projects/{project_id}/ai-participants/{id}/stats` | إحصاءات المشارك من الذكاء الاصطناعي |
| GET، POST | `/api/v1/projects/{project_id}/ai/tasks` | سرد مهام الذكاء الاصطناعي أو إنشاؤها |
| POST | `/api/v1/ai/callbacks/task/{task_id}/progress` | الإبلاغ عن تقدم المهمة |
| POST | `/api/v1/ai/callbacks/task/{task_id}/complete` | إكمال مهمة |
| POST | `/api/v1/ai/callbacks/task/{task_id}/fail` | إفشال مهمة |

## رفع الملفات

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| POST | `/api/v1/upload` | رفع ملف (`multipart/form-data`، الحقل `file`، بحد أقصى 50 MB) |
| GET | `/api/v1/uploads/{file_name}` | تنزيل ملف مرفوع |

الامتدادات المقبولة: `png` و`jpg` و`jpeg` و`gif` و`webp` و`mp4` و`webm` و`mov` و`avi` و`zip` و`gz` و`tar.gz` و`log` و`txt` و`pdf` و`json` و`csv` و`xml`.

## Webhooks

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/webhooks` | سرد webhooks |
| POST | `/api/v1/workspaces/{workspace_id}/webhooks` | إنشاء webhook (`url`، `events`؛ واختياريًا `name` و`secret` و`active` و`bot_user_id`) |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | جلب webhook |
| PATCH | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | تحديث webhook |
| DELETE | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | حذف webhook |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` | سجلات التسليم |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries/{delivery_id}` | سجل تسليم واحد |

يقبل `events` هذه الأسماء الـ 14 تحديدًا: `issue.created` و`issue.updated` و`issue.assigned` و`issue.deleted` و`issue.state_changed` و`comment.created` و`comment.updated` و`comment.deleted` و`label.added` و`label.removed` و`sprint.started` و`sprint.completed` و`ai.task_completed` و`ai.task_failed`. راجع [webhooks مساحة العمل](../workspace/#webhooks).

## الإشعارات

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/notifications` | سرد الإشعارات |
| GET | `/api/v1/notifications/unread-count` | عدد غير المقروء |
| PATCH أو PUT | `/api/v1/notifications/{id}/read` | تعليم إشعار واحد كمقروء |
| PATCH أو PUT | `/api/v1/notifications/read-all` | تعليم الكل كمقروء |
| DELETE | `/api/v1/notifications/{id}` | حذف إشعار |

## البحث

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET | `/api/v1/search?q=<query>` | بحث بالسلاسل الفرعية في المهام والمشاريع والتعليقات (`type`، `limit`) |

## الإدارة

| الطريقة | نقطة النهاية | الوصف |
|--------|----------|-------------|
| GET، POST | `/api/v1/admin/users` | سرد المستخدمين أو إنشاؤهم (مدير النظام) |
| GET، PUT، DELETE | `/api/v1/admin/users/{id}` | قراءة مستخدم أو تحديثه أو حذفه (مدير النظام) |
| PATCH | `/api/v1/admin/users/{id}/status` | تفعيل مستخدم أو تعطيله |
| PUT | `/api/v1/admin/users/{id}/password` | إعادة تعيين كلمة مرور مستخدم |
| GET | `/api/v1/admin/stats` | إحصاءات النظام |

## السلامة

يقع هذان المساران خارج `/api/v1`.

| الطريقة | نقطة النهاية | الوصف | المصادقة |
|--------|----------|-------------|------|
| GET | `/health` | الحيوية (liveness) | لا |
| GET | `/ready` | الجاهزية (readiness)، بما في ذلك فحص اتصال بقاعدة البيانات | لا |

## الخطوات التالية

- [المصادقة](./authentication) -- الرموز
- [نظرة عامة على الـ API](./index) -- صيغة الاستجابة والاصطلاحات
- [خادم MCP](../mcp-server/) -- واجهة ملائمة للذكاء الاصطناعي
