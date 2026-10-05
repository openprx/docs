---
title: 投票与决策
description: Sylvode 的投票系统采用按提案设定的投票规则、基于信任分的投票权重、由 worker 结算的决策记录，以及否决与升级机制。
---

# 投票与决策

投票决定治理提案的结果。每个提案都写明其 **投票规则**；投票按投票者的信任分加权；投票窗口结束后，worker 结算投票并记录 **决策**。

## 投票流程

1. 提案进入 `voting`：由作者开启投票，或在讨论窗口结束后由 worker 推进（参见 [提案](./proposals#cycle-templates)）。
2. 参与者投票：`yes`、`no` 或 `abstain`，可附理由。投票开放期间可以撤回投票。
3. 投票窗口结束后，worker 统计票数、应用投票规则，并将提案设为 `approved` 或 `rejected`。
4. 创建记录结果的决策记录。

投票窗口结束后提交的投票会被拒绝，即使 worker 尚未结算该提案。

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

## 投票规则

| `voting_rule` | 通过条件 |
|---------------|----------|
| `simple_majority`（默认） | 加权赞成票大于加权反对票 |
| `absolute_majority` | 加权赞成票至少占加权赞成票与反对票之和的 67% |
| `consensus` | 加权赞成票至少占加权赞成票与反对票之和的 80% |

弃权票会被计数，但不按权重计入结果。没有任何赞成或反对票的提案会被拒绝。

## 加权投票

每张票按投票者的投票权重计算，权重取自其在提案所属项目（及域）中的信任分，范围在 0.5 到 2.0 之间。权重的计算方式见 [信任分](./trust-scores)。

## 治理配置 {#governance-configuration}

治理设置 **按项目** 保存，可通过 `GET` / `PUT /api/v1/governance/config`（带 `project_id`）读写，也可在 **Governance → Config** 页面设置：

| 字段 | 说明 |
|------|------|
| `review_required` | 布尔型评审设置，也会出现在项目的治理上下文中 |
| `auto_review_days` | 投票结束后经过多少天提案的影响评审到期（`>= 0`；不存在配置时为 `30`） |
| `review_reminder_days` | 评审提醒设置，单位为天（`>= 0`） |
| `audit_report_cron` | 审计报告的调度计划 |
| `trust_update_mode` | 信任分更新模式，最多 30 个字符的字符串 |
| `config` | 其他 JSON 设置 |

```bash
curl -X PUT http://localhost:8081/api/v1/governance/config \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"project_id": "<project_uuid>", "review_required": true, "auto_review_days": 7}'
```

投票阈值不是配置项：它们来自每个提案的 `voting_rule` 和 `cycle_template`。

## 决策记录

worker 结算投票时会创建一条 **决策记录**，包含：

- 提案
- 结果（`approved` 或 `rejected`）
- 赞成率
- 总票数以及赞成、反对、弃权票数
- 决策时间

没有用于编辑或删除决策记录的端点。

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

## 否决与升级 {#veto-and-escalation}

否决权按项目和决策域授予（`POST /api/v1/vetoers`，带 `user_id`、`project_id`、`domain`）。

1. **否决。** 提案某个域的否决权人可以对处于 `open` 或 `voting` 的提案说明理由并否决（`POST /api/v1/proposals/{id}/veto`），提案变为 `vetoed`。否决权人可以撤回仍然有效的否决（`DELETE`）。
2. **升级。** 只有提案作者可以升级有效的否决（`POST /api/v1/proposals/{id}/veto/escalation`）。
3. **升级投票。** 升级后 48 小时内，该否决所属域的否决权人投票决定推翻或维持否决（`POST /api/v1/proposals/{id}/veto/escalation/vote`，带 `{"overturn": true}` 或 `false`）。当该域至少三分之二的否决权人投票推翻时，否决被推翻：若提案的投票窗口仍未结束，提案回到 `voting`，否则回到 `open`。

## 审计日志

提案变更、配置变更等治理操作会写入 `governance_audit_logs`，记录操作者、操作、资源以及变更前后的值：

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/governance/audit-logs?project_id=<project_uuid>"
```

筛选参数：`project_id`、`action`、`resource_type`、`actor_id`、`start_at`、`end_at`，以及 `page` 和 `per_page`。

## 决策域

决策域按项目对提案进行分类（例如 "architecture" 或 "process"）。否决权人和信任分都限定在域内。域通过 `/api/v1/projects/{project_id}/domains` 管理。

## 下一步

- [信任分](./trust-scores) -- 投票权重如何得出
- [提案](./proposals) -- 提案生命周期
- [治理概述](./index) -- 全部治理模块
