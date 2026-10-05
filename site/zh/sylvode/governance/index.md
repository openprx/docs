---
title: 治理中心
description: Sylvode 的治理中心提供提案、投票规则、决策记录、信任分、否决与升级、申诉、影响评审和审计日志，实现透明的团队决策。
---

# 治理中心

治理中心为项目管理带来结构化的决策机制。它提供提案、投票、决策记录、信任分、否决与升级、申诉、影响评审和审计日志。

## 为什么需要治理？

- **决策有记录。** 提案、投票和决策都会被保存，治理操作会写入审计日志。
- **规则明确。** 每个提案都会写明其投票规则和评审周期。
- **权力分散。** 否决权人可以阻止提案，提案作者可以将否决升级为由该域否决权人参与的投票。
- **参与权重取决于过往表现。** 按项目和域计算的信任分决定每位投票者的投票权重。

## 治理模块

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

| 模块 | 说明 |
|------|------|
| [提案](./proposals) | 创建、讨论、提交提案并对其投票 |
| [投票与决策](./voting) | 投票规则、加权计票、决策记录、否决与升级 |
| [信任分](./trust-scores) | 按项目和域计算的用户评分、等级、投票权重和申诉 |
| 决策域 | 按项目划分的域，提案、否决权人和信任分都限定在域内 |
| 影响评审 | 决策后的评审，包含参与者 |
| 审计日志 | 治理操作记录 |

网页 UI 提供 **Proposals**、**Governance**（含 **Config** 和 **Audit logs**）、**Proposal templates**、**Impact reviews**、**Trust board** 和 **Decisions analytics** 页面。

## 数据库表

治理模块将数据存储在以下表中：

| 表 | 用途 |
|----|------|
| `proposals` | 提案记录 |
| `proposal_templates` | 可复用的提案模板 |
| `proposal_comments` | 提案讨论 |
| `proposal_issue_links` | 提案与 Issue 的关联 |
| `votes` | 单条投票 |
| `decisions` | 决策记录 |
| `decision_domains` | 决策域 |
| `decision_audit_reports` | 审计报告 |
| `governance_configs` | 按项目的治理设置 |
| `governance_audit_logs` | 治理操作日志 |
| `vetoers` | 拥有否决权的用户，按项目和域划分 |
| `veto_events` | 否决与升级 |
| `appeals` | 针对信任分变更的申诉 |
| `trust_scores` | 当前信任分 |
| `trust_score_logs` | 信任分变更历史 |
| `impact_reviews` | 影响评审 |
| `impact_metrics` | 影响评审指标 |
| `review_participants` | 影响评审参与者 |
| `feedback_loop_links` | 反馈环关联 |

## API 端点

所有路径均相对于 `/api/v1`：

| 类别 | 路径 | 操作 |
|------|------|------|
| 提案 | `/proposals`, `/proposals/{id}`, `/proposals/{id}/submit`, `/proposals/{id}/start-voting`, `/proposals/{id}/archive`, `/proposals/{id}/votes`, `/proposals/{id}/comments`, `/proposals/{id}/issues` | 创建、更新、提交、投票、评论、关联 Issue、归档 |
| 否决 | `/proposals/{id}/veto`, `/proposals/{id}/veto/escalation`, `/proposals/{id}/veto/escalation/vote`, `/vetoers` | 否决、撤回、升级、对升级投票、管理否决权人 |
| 决策 | `/decisions`, `/decisions/{id}`, `/proposals/{id}/decision`, `/decisions/analytics` | 决策记录 |
| 治理 | `/governance/config`, `/governance/audit-logs` | 按项目配置、审计日志 |
| 信任分 | `/trust-scores`, `/trust-scores/{user_id}`, `/trust-scores/{user_id}/history`, `/trust-scores/appeals` | 评分、历史、申诉 |
| 模板 | `/proposal-templates` | 提案模板 |
| 影响评审 | `/proposals/{id}/impact-review`, `/impact-reviews` | 影响评审及参与者 |
| 域 | `/projects/{project_id}/domains`, `/decision-domains` | 决策域 |

完整列表见 [端点参考](../api/endpoints)。

## MCP 工具

| 工具 | 必填参数 | 说明 |
|------|----------|------|
| `proposals.list` | `project_id` | 列出提案；可选 `status`、`proposal_type`、`domain` 筛选 |
| `proposals.get` | `proposal_id` | 获取提案详情 |
| `proposals.create` | `title`, `content`, `project_id` | 以草稿状态创建提案 |
| `proposals.create_from_result` | `check_result_id` | 从检查结果创建提案 |
| `check_results.create` | `project_id`, `title`, `summary` | 为高风险操作记录检查结果 |
| `context.get_governance` | `project_id` | 项目的治理与工作流上下文 |

## 下一步

- [提案](./proposals) -- 创建和管理提案
- [投票与决策](./voting) -- 投票规则与决策
- [信任分](./trust-scores) -- 信任分的工作原理
