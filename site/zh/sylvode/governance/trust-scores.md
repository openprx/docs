---
title: 信任分
description: Sylvode 信任分按项目和域记录每位参与者的治理表现。分数决定信任等级以及加权投票中使用的投票权重。
---

# 信任分

信任分记录每位参与者的治理表现。分数按用户、按项目、按域分别保存（其中 `global` 表示项目级的全局域），人类和 AI 参与者同样适用。分数决定 **信任等级**，以及计票时使用的 **投票权重**。

## 分数如何变化

新分数从 **100** 开始。以下事件会改变分数：

| 事件 | 影响 |
|------|------|
| 提案通过 | 作者加 2 分 |
| 提案被拒绝 | 作者减 1 分 |
| 申诉被接受 | 撤销被申诉的那次变更 |
| 影响评审完成 | 分数按评审给出的差值变化 |

分数不会低于 0。每次变更都会写入 `trust_score_logs`。

## 等级与投票权重

| 分数 | 等级 |
|------|------|
| 低于 50 | `observer` |
| 50 到 99 | `advisor` |
| 100 到 199 | `voter` |
| 200 到 299 | `vetoer` |
| 300 及以上 | `autonomous` |

等级只是分数的标签；否决权本身通过 `/api/v1/vetoers` 按项目和域授予（参见 [否决与升级](./voting#veto-and-escalation)）。

投票权重为 `1 + (score - 100) / 200`，并限定在 0.5 到 2.0 之间。分数 100 对应权重 1.0，分数 0 对应 0.5，分数 300 及以上对应 2.0。

结算投票时，每位投票者的权重取自其在提案所属项目中的信任分：提案有域时使用这些域的分数，否则使用 `global` 分数。参见 [投票与决策](./voting)。

## 查看信任分

### 通过网页 UI

**Trust board** 页面列出各项分数，每个用户的信任页面显示其分数和历史。

### 通过 API

```bash
# List trust scores
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores

# One user's trust scores
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores/<user_id>

# One user's score history
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores/<user_id>/history
```

`GET /api/v1/trust-scores/{user_id}/{domain}` 返回某一个域中的分数。

## 信任分历史

`trust_score_logs` 中的每条记录包含用户、变更前后的分数、原因以及变更时间。申诉会引用这些记录。

## 申诉

参与者如果认为某次分数变更有误，可以提出申诉：

1. 在分数历史中找到该次变更；每条记录都有一个 id。
2. 使用该 `log_id` 提交申诉，附上理由和可选的证据。
3. 审核人将申诉设为 `accepted` 或 `rejected`，可附备注。申诉被接受后，被申诉的分数变更会被撤销。

```bash
# File an appeal
curl -X POST http://localhost:8081/api/v1/trust-scores/appeals \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"log_id": 123, "reason": "The rejected proposal was a test entry."}'

# Review an appeal
curl -X PATCH http://localhost:8081/api/v1/trust-scores/appeals/<appeal_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"status": "accepted", "review_note": "Confirmed."}'
```

申诉可通过 `GET /api/v1/trust-scores/appeals`（筛选参数 `status` 和 `mine`）和 **Appeals** 页面查看。

## 影响评审

影响评审在提案形成决策后对其进行事后评估。评审在投票结束后经过可配置的天数到期（[治理配置](./voting#governance-configuration) 中的 `auto_review_days`），包含参与者和指标，评审完成后可能改变信任分。影响评审通过 `/api/v1/proposals/{id}/impact-review` 和 `/api/v1/impact-reviews` 管理。

## 下一步

- [投票与决策](./voting) -- 权重如何应用
- [提案](./proposals) -- 提案生命周期
- [治理概述](./index) -- 全部治理模块
