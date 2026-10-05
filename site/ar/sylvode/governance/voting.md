---
title: التصويت والقرارات
description: يستخدم نظام التصويت في Sylvode قواعد تصويت لكل مقترح، وأوزان أصوات مستمدة من درجات الثقة، وسجلات قرارات يحسمها الـ worker، وحق النقض مع التصعيد.
---

# التصويت والقرارات

يحسم التصويت نتيجة مقترح الحوكمة. يحدد كل مقترح **قاعدة التصويت** الخاصة به؛ وتُوزن الأصوات بدرجات ثقة المصوّتين؛ وعند انتهاء نافذة التصويت، يحسم الـ worker التصويت ويسجّل **قرارًا**.

## عملية التصويت

1. يدخل المقترح الحالة `voting`، إما عندما يبدأ كاتبه التصويت أو عندما ينقله الـ worker بعد نافذة النقاش (راجع [المقترحات](./proposals#cycle-templates)).
2. يدلي المشاركون بأصواتهم: `yes` أو `no` أو `abstain`، مع سبب اختياري. يمكن سحب الصوت ما دام التصويت مفتوحًا.
3. عند انقضاء نافذة التصويت، يفرز الـ worker الأصوات، ويطبّق قاعدة التصويت، ويعيّن المقترح إلى `approved` أو `rejected`.
4. يُنشأ سجل قرار يتضمن النتيجة.

تُرفض الأصوات المُدلى بها بعد انقضاء نافذة التصويت، حتى قبل أن يحسم الـ worker المقترح.

```bash
# Cast a vote
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/votes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"choice": "yes", "reason": "Improves type safety"}'

# Withdraw your vote
curl -X DELETE http://localhost:8081/api/v1/proposals/<proposal_id>/votes/mine \
  -H "Authorization: Bearer <token>"
```

## قواعد التصويت

| `voting_rule` | تتم الموافقة عندما |
|---------------|---------------|
| `simple_majority` (الافتراضي) | تكون أصوات yes الموزونة أكبر من أصوات no الموزونة |
| `absolute_majority` | تبلغ أصوات yes الموزونة 67% على الأقل من مجموع yes وno الموزونة |
| `consensus` | تبلغ أصوات yes الموزونة 80% على الأقل من مجموع yes وno الموزونة |

تُحتسب حالات الامتناع لكنها لا تدخل بوزنها في النتيجة. يُرفض المقترح الذي لا يحصل على أي صوت yes أو no.

## الأصوات الموزونة

يُحتسب كل صوت بوزن صوت المصوّت، المأخوذ من درجة ثقته في مشروع المقترح (ومجالاته)، بين 0.5 و2.0. راجع [درجات الثقة](./trust-scores) لمعرفة كيفية اشتقاق الوزن.

## إعدادات الحوكمة {#governance-configuration}

تُخزَّن إعدادات الحوكمة **لكل مشروع**، وتُقرأ أو تُكتب عبر `GET` / `PUT /api/v1/governance/config` (مع `project_id`)، أو في صفحة **Governance → Config**:

| الحقل | الوصف |
|-------|-------------|
| `review_required` | إعداد مراجعة منطقي، يُذكر أيضًا في سياق الحوكمة الخاص بالمشروع |
| `auto_review_days` | عدد الأيام بعد انتهاء التصويت التي تستحق عندها مراجعة تأثير المقترح (`>= 0`؛ و`30` عند عدم وجود إعدادات) |
| `review_reminder_days` | إعداد تذكير المراجعة بالأيام (`>= 0`) |
| `audit_report_cron` | جدول تقارير التدقيق |
| `trust_update_mode` | وضع تحديث الثقة، وهو سلسلة لا تتجاوز 30 حرفًا |
| `config` | إعدادات JSON إضافية |

```bash
curl -X PUT http://localhost:8081/api/v1/governance/config \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"project_id": "<project_uuid>", "review_required": true, "auto_review_days": 7}'
```

عتبات التصويت ليست إعدادات قابلة للتهيئة: بل تأتي من `voting_rule` و`cycle_template` الخاصين بكل مقترح.

## سجلات القرارات

عندما يحسم الـ worker تصويتًا، يُنشئ **سجل قرار** يحتوي على:

- المقترح
- النتيجة (`approved` أو `rejected`)
- نسبة الموافقة
- إجمالي عدد الأصوات وأعداد أصوات yes وno والامتناع
- وقت القرار

لا توجد نقاط نهاية لتعديل سجل قرار أو حذفه.

```bash
# List decisions
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/decisions

# Get a specific decision
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/decisions/<decision_id>

# The decision of one proposal
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/proposals/<proposal_id>/decision
```

## النقض والتصعيد {#veto-and-escalation}

يُمنح حق النقض لكل مشروع ومجال قرار (`POST /api/v1/vetoers` مع `user_id` و`project_id` و`domain`).

1. **النقض.** ينقض صاحب حق نقض في أحد مجالات المقترح مقترحًا في الحالة `open` أو `voting`، مع ذكر سبب (`POST /api/v1/proposals/{id}/veto`). يصبح المقترح `vetoed`. يستطيع صاحب حق النقض سحب نقض نشط (`DELETE`).
2. **التصعيد.** لا يستطيع تصعيد نقض نشط إلا كاتب المقترح (`POST /api/v1/proposals/{id}/veto/escalation`).
3. **التصويت على التصعيد.** خلال 48 ساعة من التصعيد، يصوّت أصحاب حق النقض في مجال النقض على إلغائه أو تأييده (`POST /api/v1/proposals/{id}/veto/escalation/vote` مع `{"overturn": true}` أو `false`). عندما يصوّت ثلثا أصحاب حق النقض في ذلك المجال على الأقل لصالح الإلغاء، يُلغى النقض ويعود المقترح إلى `voting` إذا كانت نافذة التصويت لا تزال مفتوحة، وإلا فإلى `open`.

## سجلات التدقيق

تُكتب إجراءات الحوكمة، مثل تغييرات المقترحات والإعدادات، في `governance_audit_logs` مع الفاعل والإجراء والمورد والقيم القديمة والجديدة:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/governance/audit-logs?project_id=<project_uuid>"
```

المرشحات: `project_id` و`action` و`resource_type` و`actor_id` و`start_at` و`end_at`، بالإضافة إلى `page` و`per_page`.

## مجالات القرار

تصنّف مجالات القرار المقترحات لكل مشروع (مثل "architecture" أو "process"). يُحصر أصحاب حق النقض ودرجات الثقة في المجالات. تُدار المجالات تحت `/api/v1/projects/{project_id}/domains`.

## الخطوات التالية

- [درجات الثقة](./trust-scores) -- كيف تُشتق أوزان الأصوات
- [المقترحات](./proposals) -- دورة حياة المقترح
- [نظرة عامة على الحوكمة](./index) -- جميع وحدات الحوكمة
