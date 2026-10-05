---
title: Sprint 管理
description: 使用 Sylvode 的 Sprint 在时间盒迭代中计划和跟踪工作。创建 Sprint、分配 Issue，并推进 Sprint 的状态。
---

# Sprint 管理

Sprint 是用于组织和跟踪工作的时间盒迭代。每个 Sprint 属于一个项目，包含名称、可选的日期和状态。在网页 UI 中，Sprint 在项目的 **Cycles** 视图中管理。

## 创建 Sprint

### 通过 API

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/sprints \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Sprint 1",
    "start_date": "2026-03-24",
    "end_date": "2026-04-07"
  }'
```

### 通过 MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "sprints.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "name": "Sprint 1",
      "start_date": "2026-03-24",
      "end_date": "2026-04-07"
    }
  }
}
```

## Sprint 字段

| 字段 | API 名称 | 必填 | 说明 |
|------|----------|------|------|
| 名称 | `name` | 是 | Sprint 名称（如 "Sprint 1"） |
| 描述 | `description` | 否 | Sprint 目标或备注 |
| 开始日期 | `start_date` | 否 | Sprint 开始日期 |
| 结束日期 | `end_date` | 否 | Sprint 结束日期 |
| 状态 | `status` | 否 | `planned`（默认）、`active`、`completed` 或 `cancelled` |

状态需要在创建或更新 Sprint 时显式设置。将 Sprint 状态改为 `active` 会触发 webhook 事件 `sprint.started`，改为 `completed` 会触发 `sprint.completed`。

## 分配 Issue 到 Sprint

设置 Issue 的 `sprint_id`：

```bash
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"sprint_id": "<sprint_uuid>"}'
```

MCP 工具 `work_items.create` 和 `work_items.update` 同样接受 `sprint_id`。

## Sprint 端点

| 方法 | 端点 | 说明 |
|------|------|------|
| POST | `/api/v1/projects/{project_id}/sprints` | 创建 Sprint |
| GET | `/api/v1/projects/{project_id}/sprints` | 列出项目的 Sprint |
| PUT | `/api/v1/sprints/{id}` | 更新 Sprint，包括其状态 |
| DELETE | `/api/v1/sprints/{id}` | 删除 Sprint |

## Sprint 计划流程

典型的周期：

1. **创建 Sprint**，设置开始和结束日期；初始状态为 `planned`。
2. **梳理 Backlog**，为要纳入的 Issue 设置 `sprint_id`。
3. **为 Sprint 中的 Issue 设置优先级和负责人**。
4. **开始 Sprint**，将其状态设为 `active`。
5. **在面板上跟踪进度**。
6. **完成 Sprint**，将其状态设为 `completed`。

## MCP 工具

| 工具 | 必填参数 | 说明 |
|------|----------|------|
| `sprints.list` | `project_id` | 列出项目中的 Sprint |
| `sprints.create` | `project_id`, `name` | 创建 Sprint；可选 `description`、`start_date`、`end_date`、`status` |
| `sprints.update` | `sprint_id` | 更新名称、日期或状态 |
| `sprints.delete` | `sprint_id` | 删除 Sprint |

CLI 提供 `sylvode sprints list --project <PROJECT>`。

## 下一步

- [工作流状态](./workflow) -- Issue 状态
- [标签](./labels) -- 为 Issue 分类
- [Issue 概述](./index) -- Issue 字段
