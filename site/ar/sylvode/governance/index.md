---
title: مركز الحوكمة
description: يوفر مركز الحوكمة في Sylvode المقترحات وقواعد التصويت وسجلات القرارات ودرجات الثقة وحق النقض والتصعيد والاستئنافات ومراجعات التأثير وسجلات التدقيق من أجل اتخاذ قرارات شفافة داخل الفريق.
---

# مركز الحوكمة

يضيف مركز الحوكمة اتخاذ قرارات منظَّمًا إلى إدارة المشاريع. يوفر المقترحات والتصويت وسجلات القرارات ودرجات الثقة وحق النقض والتصعيد والاستئنافات ومراجعات التأثير وسجلات التدقيق.

## لماذا الحوكمة؟

- **القرارات موثّقة.** تُخزَّن المقترحات والأصوات والقرارات، وتُكتب إجراءات الحوكمة في سجل تدقيق.
- **القواعد صريحة.** يحدد كل مقترح قاعدة التصويت الخاصة به ودورة المراجعة الخاصة به.
- **السلطة موزّعة.** يستطيع أصحاب حق النقض إيقاف مقترح، ويستطيع كاتب المقترح تصعيد النقض إلى تصويت بين أصحاب حق النقض في ذلك المجال.
- **المشاركة موزونة بالسجل السابق.** تحدد درجات الثقة لكل مشروع ومجال وزن صوت كل مصوّت.

## وحدات الحوكمة

```mermaid
graph TB
    GOV["Governance Center"]
    GOV --> PROP["Proposals<br/>Draft · Open · Voting"]
    GOV --> VOTE["Voting<br/>Rules · Weighted tally"]
    GOV --> DEC["Decision Records"]
    GOV --> VETO["Veto & Escalation"]
    GOV --> TRUST["Trust Scores<br/>Levels · History · Appeals"]
    GOV --> AUDIT["Audit Logs"]

    PROP --> VOTE
    VOTE --> DEC
    VETO --> PROP
    TRUST --> VOTE
```

| الوحدة | الوصف |
|--------|-------------|
| [المقترحات](./proposals) | إنشاء المقترحات ومناقشتها وتقديمها والتصويت عليها |
| [التصويت والقرارات](./voting) | قواعد التصويت، والفرز الموزون، وسجلات القرارات، والنقض والتصعيد |
| [درجات الثقة](./trust-scores) | درجات لكل مستخدم حسب المشروع والمجال، والمستويات، وأوزان الأصوات، والاستئنافات |
| مجالات القرار | مجالات لكل مشروع تُحصر فيها المقترحات وأصحاب حق النقض ودرجات الثقة |
| مراجعات التأثير | مراجعات لاحقة للقرار مع مشاركين |
| سجلات التدقيق | سجل إجراءات الحوكمة |

تحتوي واجهة الويب على الصفحات **Proposals** و**Governance** (مع **Config** و**Audit logs**) و**Proposal templates** و**Impact reviews** و**Trust board** و**Decisions analytics**.

## جداول قاعدة البيانات

تخزّن وحدة الحوكمة بياناتها في الجداول التالية:

| الجدول | الغرض |
|-------|---------|
| `proposals` | سجلات المقترحات |
| `proposal_templates` | قوالب مقترحات قابلة لإعادة الاستخدام |
| `proposal_comments` | النقاش حول المقترحات |
| `proposal_issue_links` | الروابط بين المقترحات والمهام |
| `votes` | الأصوات الفردية |
| `decisions` | سجلات القرارات |
| `decision_domains` | مجالات القرار |
| `decision_audit_reports` | تقارير التدقيق |
| `governance_configs` | إعدادات الحوكمة لكل مشروع |
| `governance_audit_logs` | سجل إجراءات الحوكمة |
| `vetoers` | المستخدمون أصحاب حق النقض، لكل مشروع ومجال |
| `veto_events` | حالات النقض والتصعيد |
| `appeals` | الاستئنافات على تغييرات درجات الثقة |
| `trust_scores` | درجات الثقة الحالية |
| `trust_score_logs` | سجل تغييرات درجات الثقة |
| `impact_reviews` | مراجعات التأثير |
| `impact_metrics` | مقاييس مراجعات التأثير |
| `review_participants` | المشاركون في مراجعات التأثير |
| `feedback_loop_links` | روابط حلقة التغذية الراجعة |

## نقاط نهاية الـ API

جميع المسارات نسبية إلى `/api/v1`:

| الفئة | المسارات | العمليات |
|----------|-------|------------|
| المقترحات | `/proposals`، `/proposals/{id}`، `/proposals/{id}/submit`، `/proposals/{id}/start-voting`، `/proposals/{id}/archive`، `/proposals/{id}/votes`، `/proposals/{id}/comments`، `/proposals/{id}/issues` | الإنشاء، التحديث، التقديم، التصويت، التعليق، ربط المهام، الأرشفة |
| النقض | `/proposals/{id}/veto`، `/proposals/{id}/veto/escalation`، `/proposals/{id}/veto/escalation/vote`، `/vetoers` | النقض، السحب، التصعيد، التصويت على التصعيد، إدارة أصحاب حق النقض |
| القرارات | `/decisions`، `/decisions/{id}`، `/proposals/{id}/decision`، `/decisions/analytics` | سجلات القرارات |
| الحوكمة | `/governance/config`، `/governance/audit-logs` | الإعدادات لكل مشروع، سجلات التدقيق |
| درجات الثقة | `/trust-scores`، `/trust-scores/{user_id}`، `/trust-scores/{user_id}/history`، `/trust-scores/appeals` | الدرجات، السجل، الاستئنافات |
| القوالب | `/proposal-templates` | قوالب المقترحات |
| مراجعات التأثير | `/proposals/{id}/impact-review`، `/impact-reviews` | مراجعات التأثير والمشاركون |
| المجالات | `/projects/{project_id}/domains`، `/decision-domains` | مجالات القرار |

راجع [مرجع نقاط النهاية](../api/endpoints) للقائمة الكاملة.

## أدوات MCP

| الأداة | المعاملات المطلوبة | الوصف |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | سرد المقترحات؛ مع المرشحات الاختيارية `status` و`proposal_type` و`domain` |
| `proposals.get` | `proposal_id` | جلب تفاصيل المقترح |
| `proposals.create` | `title`، `content`، `project_id` | إنشاء مقترح في حالة المسودة |
| `proposals.create_from_result` | `check_result_id` | إنشاء مقترح من نتيجة فحص |
| `check_results.create` | `project_id`، `title`، `summary` | تسجيل نتيجة فحص لإجراء عالي المخاطر |
| `context.get_governance` | `project_id` | سياق الحوكمة وسير العمل لمشروع |

## الخطوات التالية

- [المقترحات](./proposals) -- إنشاء المقترحات وإدارتها
- [التصويت والقرارات](./voting) -- قواعد التصويت والقرارات
- [درجات الثقة](./trust-scores) -- كيف تعمل درجات الثقة
