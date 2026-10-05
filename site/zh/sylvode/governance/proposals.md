---
title: 提案
description: 在 Sylvode 中创建、讨论、提交治理提案并对其投票。涵盖提案类型、周期模板、提案模板、评论和关联 Issue。
---

# 提案

提案是 Sylvode 治理决策的入口。提案描述一项需要团队参与的变更或决策，并沿着固定的生命周期推进：从草稿到投票，再到形成决策。

## 提案生命周期

```mermaid
graph LR
    DRAFT["draft"] -->|submit| OPEN["open"]
    OPEN -->|start-voting or discussion window ends| VOTING["voting"]
    VOTING -->|voting window ends| APPROVED["approved"]
    VOTING -->|voting window ends| REJECTED["rejected"]
    OPEN -->|veto| VETOED["vetoed"]
    VOTING -->|veto| VETOED
```

| 状态 | 如何进入该状态 |
|------|----------------|
| `draft` | 创建后即处于此状态。只有草稿可以编辑。 |
| `open` | 作者提交提案（`POST /proposals/{id}/submit`），讨论窗口开始。 |
| `voting` | 作者开启投票（`POST /proposals/{id}/start-voting`），或讨论窗口结束后由 worker 推进。 |
| `approved` / `rejected` | 投票窗口结束后，worker 结算投票并记录决策。 |
| `vetoed` | 提案处于 `open` 或 `voting` 时，被其某个域的否决权人否决。 |
| `archived` | 作者或管理员将其归档（`POST /proposals/{id}/archive`）。 |

### 周期模板 {#cycle-templates}

周期模板设定讨论窗口和投票窗口：

| `cycle_template` | 讨论 | 投票 |
|------------------|-----:|-----:|
| `rapid` | 1 小时 | 1 小时 |
| `fast` | 24 小时 | 24 小时 |
| `standard` | 72 小时 | 48 小时 |
| `critical` | 168 小时 | 72 小时 |

未指定时，默认值取决于提案类型：`architecture` 和 `resource` 为 `standard`，`governance` 为 `critical`，其余类型为 `rapid`。

## 创建提案

### 通过网页 UI

打开 **Proposals**，新建提案并填写标题、类型、内容和域。

### 通过 API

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

| 字段 | 必填 | 取值 |
|------|------|------|
| `title` | 是 | -- |
| `proposal_type` | 是 | `feature`, `architecture`, `priority`, `resource`, `governance`, `bugfix` |
| `content` | 是 | 提案正文 |
| `domains` | 是 | 至少一个决策域 |
| `voting_rule` | 否 | `simple_majority`（默认）、`absolute_majority`、`consensus` |
| `cycle_template` | 否 | `rapid`, `fast`, `standard`, `critical` |
| `template_id` | 否 | 用于填充字段的提案模板 |
| `workspace_id` | 否 | 仅当无法从模板或作者唯一所属的工作区推断时才需要 |

### 通过 MCP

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

## 提案模板

模板用于按项目统一提案格式。模板包含 `name`、可选的 `description` 和 `template_type`、JSON 格式的 `content`，以及 `is_default` / `is_active` 标志。模板通过 `/api/v1/proposal-templates` 和 **Proposal templates** 页面管理。未启用的模板不能用于创建提案。

## 关联提案到 Issue

向 `POST /api/v1/proposals/{id}/issues` 提交 `issue_id` 即可将 Issue 关联到提案；`GET` 列出已关联的 Issue，`DELETE /api/v1/proposals/{proposal_id}/issues/{issue_id}` 删除关联。关联关系存储在 `proposal_issue_links` 中。

## 提案评论

每个提案都有独立的讨论线程，与 Issue 评论分开。评论包含 `content` 和 `comment_type`：`support`、`concern`、`objection`、`amendment` 或 `general`。

```bash
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"comment_type": "concern", "content": "What about the build time?"}'
```

## MCP 工具

| 工具 | 必填参数 | 说明 |
|------|----------|------|
| `proposals.list` | `project_id` | 列出提案；可选 `status`、`proposal_type`、`domain` 筛选 |
| `proposals.get` | `proposal_id` | 获取提案详情 |
| `proposals.create` | `title`, `content`, `project_id` | 以草稿状态创建提案 |
| `proposals.create_from_result` | `check_result_id` | 从检查结果创建提案 |

## 下一步

- [投票与决策](./voting) -- 如何计票以及如何记录决策
- [信任分](./trust-scores) -- 信任分如何决定投票权重
- [治理概述](./index) -- 全部治理模块
