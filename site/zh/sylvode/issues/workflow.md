---
title: 工作流状态
description: Sylvode 的 Issue 遵循工作流。了解内置状态、自定义工作流、生效工作流的解析方式以及看板面板。
---

# 工作流状态

Sylvode 中的每个 Issue 都有一个 **状态**，表示其在工作流中的位置。看板面板为每个状态显示一列。

Sylvode 内置一个包含四个状态的系统工作流，并支持自定义工作流。适用于某个项目的工作流（即其 **生效工作流**）按项目、工作区、系统默认的顺序解析。

## 内置状态

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> DN["Done"]
```

| 状态 | Key | 类别 | 初始状态 | 终止状态 |
|------|-----|------|----------|----------|
| Backlog | `backlog` | `active` | 是 | 否 |
| Todo | `todo` | `active` | 否 | 否 |
| In Progress | `in_progress` | `active` | 否 | 否 |
| Done | `done` | `done` | 否 | 是 |

系统默认工作流不可修改。如需更改状态，请创建自定义工作流。其中的 `done` 类别由创建该工作流的迁移设定；你自己创建的状态只能从 [自定义工作流](#custom-workflows) 中列出的类别里选择。

## 状态变更

API 只检查新状态是否属于项目的生效工作流，不限制状态之间的先后顺序。任何状态都可以切换到其他任何状态。

如果提交的状态不属于生效工作流，请求会被拒绝，返回的错误信封中 `code` 为 `400`，消息会列出允许的状态（`state must be one of: ...`）。

## 自定义工作流 {#custom-workflows}

项目的生效工作流按以下顺序解析：

```
Project workflow  >  Workspace workflow  >  System default
```

工作流按工作区创建，再分配给项目；REST API 没有将工作流分配给整个工作区的端点。自定义工作流存储在 `workflows` 和 `workflow_states` 表中（迁移 `0024_workflow_config.sql`）。

每个状态具有以下属性：

| 字段 | 类型 | 说明 |
|------|------|------|
| `key` | 字符串 | 机器可读标识符（如 `in_review`），在工作流内唯一 |
| `display_name` | 字符串 | 人类可读名称（如 "In Review"） |
| `category` | 字符串 | `unstarted`、`active`、`completed` 或 `cancelled`（默认 `active`） |
| `position` | 整数 | 显示顺序，在工作流内唯一 |
| `color` | 字符串 | 状态徽章的颜色 |
| `is_initial` | 布尔值 | 是否为新 Issue 的默认状态 |
| `is_terminal` | 布尔值 | 是否表示完成状态 |

### 通过 API 创建自定义工作流

**第一步 -- 在工作区中创建工作流：**

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/workflows \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Engineering Flow",
    "description": "Adds review and QA states"
  }'
```

**第二步 -- 向工作流添加状态：**

```bash
curl -X POST http://localhost:8081/api/v1/workflows/<workflow_id>/states \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "key": "in_review",
    "display_name": "In Review",
    "category": "active",
    "position": 4,
    "color": "#f59e0b",
    "is_initial": false,
    "is_terminal": false
  }'
```

**第三步 -- 将工作流分配给项目：**

```bash
curl -X PUT http://localhost:8081/api/v1/projects/<project_id>/workflow \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"workflow_id": "<workflow_id>"}'
```

发送 `"workflow_id": null` 会移除项目自身的工作流，使工作区或系统工作流重新生效。

### 工作流端点

| 方法 | 端点 | 说明 |
|------|------|------|
| POST | `/api/v1/workspaces/{workspace_id}/workflows` | 创建工作流（`name`，可选 `description`） |
| GET | `/api/v1/workspaces/{workspace_id}/workflows` | 列出工作流 |
| GET / PUT / DELETE | `/api/v1/workflows/{workflow_id}` | 读取、更新或删除工作流 |
| GET / POST | `/api/v1/workflows/{workflow_id}/states` | 列出或添加状态 |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | 调整状态顺序（`state_ids`） |
| PUT / DELETE | `/api/v1/workflow-states/{state_id}` | 更新或删除状态 |
| PUT | `/api/v1/projects/{project_id}/workflow` | 将工作流分配给项目（`workflow_id`） |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | 读取项目的生效工作流 |

网页 UI 在 **Workspace → Workflows** 下管理工作流。

### 示例：6 状态工程工作流

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> IR["In Review"]
    IR --> QA["QA"]
    QA --> DN["Done"]
```

| 状态 | Key | 类别 | 初始状态 | 终止状态 |
|------|-----|------|----------|----------|
| Backlog | `backlog` | `unstarted` | 是 | 否 |
| Todo | `todo` | `unstarted` | 否 | 否 |
| In Progress | `in_progress` | `active` | 否 | 否 |
| In Review | `in_review` | `active` | 否 | 否 |
| QA | `qa` | `active` | 否 | 否 |
| Done | `done` | `completed` | 否 | 是 |

## 看板面板

项目的 **Board** 视图将 Issue 显示为卡片，按生效工作流的状态顺序每个状态一列。`GET /api/v1/projects/{project_id}/board` 返回面板数据。

## 通过 API 更新状态

```bash
# Move an issue to "in_progress"
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"state": "in_progress"}'
```

## 通过 MCP 更新状态

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.update",
    "arguments": {
      "work_item_id": "<issue_uuid>",
      "state": "in_progress"
    }
  }
}
```

## 优先级

| 优先级 | 值 |
|--------|-----|
| 低 | `low` |
| 中 | `medium`（默认） |
| 高 | `high` |
| 紧急 | `urgent` |

## 下一步

- [Sprint 计划](./sprints) -- 将 Issue 组织到 Sprint 中
- [标签](./labels) -- 为 Issue 分类
- [Issue 概述](./index) -- Issue 字段
