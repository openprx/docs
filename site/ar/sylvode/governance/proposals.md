---
title: المقترحات
description: أنشئ مقترحات الحوكمة وناقشها وقدّمها وصوّت عليها في Sylvode. أنواع المقترحات وقوالب الدورات والقوالب والتعليقات والمهام المرتبطة.
---

# المقترحات

المقترحات هي نقطة الدخول لقرارات الحوكمة في Sylvode. يصف المقترح تغييرًا أو قرارًا يحتاج إلى رأي الفريق، ويمر بدورة حياة ثابتة من المسودة مرورًا بالتصويت وصولًا إلى القرار.

## دورة حياة المقترح

```mermaid
graph LR
    DRAFT["draft"] -->|submit| OPEN["open"]
    OPEN -->|start-voting or discussion window ends| VOTING["voting"]
    VOTING -->|voting window ends| APPROVED["approved"]
    VOTING -->|voting window ends| REJECTED["rejected"]
    OPEN -->|veto| VETOED["vetoed"]
    VOTING -->|veto| VETOED
```

| الحالة | كيف يصل المقترح إليها |
|--------|---------------------------|
| `draft` | عند الإنشاء. لا يمكن تعديل إلا المسودات. |
| `open` | يقدّمه الكاتب (`POST /proposals/{id}/submit`). تبدأ نافذة النقاش. |
| `voting` | يبدأ الكاتب التصويت (`POST /proposals/{id}/start-voting`)، أو ينقله الـ worker عند انقضاء نافذة النقاش. |
| `approved` / `rejected` | يحسم الـ worker التصويت بعد انقضاء نافذة التصويت ويسجّل قرارًا. |
| `vetoed` | ينقضه صاحب حق نقض في أحد مجالات المقترح وهو في الحالة `open` أو `voting`. |
| `archived` | يؤرشفه الكاتب أو مدير (`POST /proposals/{id}/archive`). |

### قوالب الدورات {#cycle-templates}

يحدد قالب الدورة نافذتَي النقاش والتصويت:

| `cycle_template` | النقاش | التصويت |
|------------------|-----------:|-------:|
| `rapid` | 1 ساعة | 1 ساعة |
| `fast` | 24 ساعة | 24 ساعة |
| `standard` | 72 ساعة | 48 ساعة |
| `critical` | 168 ساعة | 72 ساعة |

عندما لا يُحدَّد، تعتمد القيمة الافتراضية على نوع المقترح: `standard` لـ `architecture` و`resource`، و`critical` لـ `governance`، و`rapid` للأنواع الأخرى.

## إنشاء مقترح

### عبر واجهة الويب

افتح **Proposals** وأنشئ مقترحًا جديدًا بعنوانه ونوعه ومحتواه ومجالاته.

### عبر الـ API

```bash
curl -X POST http://localhost:8081/api/v1/proposals \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Adopt TypeScript for frontend modules",
    "proposal_type": "architecture",
    "content": "Migrate frontend modules from JavaScript to TypeScript for better type safety.",
    "domains": ["frontend"],
    "voting_rule": "simple_majority"
  }'
```

| الحقل | مطلوب | القيم |
|-------|----------|--------|
| `title` | نعم | -- |
| `proposal_type` | نعم | `feature`، `architecture`، `priority`، `resource`، `governance`، `bugfix` |
| `content` | نعم | نص المقترح |
| `domains` | نعم | مجال قرار واحد على الأقل |
| `voting_rule` | لا | `simple_majority` (الافتراضي)، `absolute_majority`، `consensus` |
| `cycle_template` | لا | `rapid`، `fast`، `standard`، `critical` |
| `template_id` | لا | قالب مقترح تُملأ الحقول منه |
| `workspace_id` | لا | مطلوب فقط عندما يتعذر استنتاجه من القالب أو من مساحة العمل الوحيدة للكاتب |

### عبر MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "proposals.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Adopt TypeScript for frontend modules",
      "content": "Migrate frontend modules from JavaScript to TypeScript."
    }
  }
}
```

## قوالب المقترحات

توحّد القوالب المقترحات لكل مشروع. للقالب `name`، و`description` و`template_type` اختياريان، و`content` بصيغة JSON، والعلامتان `is_default` / `is_active`. تُدار تحت `/api/v1/proposal-templates` وفي صفحة **Proposal templates**. لا يمكن استخدام قالب غير نشط لإنشاء مقترح.

## ربط المقترحات بالمهام

يربط `POST /api/v1/proposals/{id}/issues` مع `issue_id` مهمةً بمقترح؛ ويسرد `GET` المهام المرتبطة، ويزيل `DELETE /api/v1/proposals/{proposal_id}/issues/{issue_id}` رابطًا. تُخزَّن الروابط في `proposal_issue_links`.

## تعليقات المقترحات

لكل مقترح سلسلة نقاش خاصة به، منفصلة عن تعليقات المهام. للتعليق `content` و`comment_type`: `support` أو `concern` أو `objection` أو `amendment` أو `general`.

```bash
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"comment_type": "concern", "content": "What about the build time?"}'
```

## أدوات MCP

| الأداة | المعاملات المطلوبة | الوصف |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | سرد المقترحات؛ مع المرشحات الاختيارية `status` و`proposal_type` و`domain` |
| `proposals.get` | `proposal_id` | جلب تفاصيل المقترح |
| `proposals.create` | `title`، `content`، `project_id` | إنشاء مقترح في حالة المسودة |
| `proposals.create_from_result` | `check_result_id` | إنشاء مقترح من نتيجة فحص |

## الخطوات التالية

- [التصويت والقرارات](./voting) -- كيف تُحتسب الأصوات وتُسجَّل القرارات
- [درجات الثقة](./trust-scores) -- كيف تحدد درجات الثقة أوزان الأصوات
- [نظرة عامة على الحوكمة](./index) -- جميع وحدات الحوكمة
