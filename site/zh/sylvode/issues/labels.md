---
title: 标签
description: 在 Sylvode 中使用彩色标签组织和分类 Issue。标签属于工作区，可用于该工作区所有项目的 Issue。
---

# 标签

标签用于对 Issue 进行分类和筛选。每个标签有名称、颜色和可选描述。标签属于 **工作区**：工作区内的每个项目都可以使用，列出某个项目的标签时返回的是其所属工作区的标签。

## 创建标签

### 通过 API

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/labels \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "bug",
    "color": "#ef4444",
    "description": "Something is not working"
  }'
```

`name` 为必填；`color` 和 `description` 为可选。

### 通过 MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "labels.create",
    "arguments": {
      "name": "bug",
      "color": "#ef4444"
    }
  }
}
```

## 标签方案示例

以下仅为建议；Sylvode 不会自动为你创建任何标签。

### 按类型

| 标签 | 颜色 | 说明 |
|------|------|------|
| `bug` | `#ef4444`（红色） | 有东西坏了 |
| `feature` | `#3b82f6`（蓝色） | 新功能请求 |
| `enhancement` | `#8b5cf6`（紫色） | 对现有功能的改进 |
| `documentation` | `#06b6d4`（青色） | 文档更新 |
| `refactor` | `#f59e0b`（琥珀色） | 代码重构 |

### 按优先级

| 标签 | 颜色 | 说明 |
|------|------|------|
| `P0-critical` | `#dc2626`（红色） | 生产环境宕机 |
| `P1-high` | `#ea580c`（橙色） | 主要功能损坏 |
| `P2-medium` | `#eab308`（黄色） | 非关键问题 |
| `P3-low` | `#22c55e`（绿色） | 锦上添花 |

## 为 Issue 添加标签

### 通过 API

```bash
# Add one label to an issue
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/<label_id> \
  -H "Authorization: Bearer <token>"

# Add several labels at once
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/batch \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"label_ids": ["<label_uuid>", "<label_uuid>"]}'
```

### 通过 MCP

| 工具 | 必填参数 | 说明 |
|------|----------|------|
| `work_items.add_label` | `work_item_id`, `label_id` | 添加一个标签 |
| `work_items.add_labels` | `work_item_id`, `label_ids` | 添加多个标签 |
| `work_items.remove_label` | `work_item_id`, `label_id` | 移除标签 |
| `work_items.list_labels` | `work_item_id` | 列出 Issue 的标签 |

## 标签端点

| 方法 | 端点 | 说明 |
|------|------|------|
| POST | `/api/v1/workspaces/{workspace_id}/labels` | 创建标签 |
| GET | `/api/v1/workspaces/{workspace_id}/labels` | 列出工作区标签 |
| GET | `/api/v1/projects/{project_id}/labels` | 列出项目可用的标签 |
| PUT | `/api/v1/labels/{id}` | 更新标签 |
| DELETE | `/api/v1/labels/{id}` | 删除标签 |
| GET | `/api/v1/issues/{issue_id}/labels` | 列出 Issue 的标签 |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | 为 Issue 添加标签 |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | 添加多个标签（`label_ids`） |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | 从 Issue 移除标签 |

## 标签管理 MCP 工具

| 工具 | 必填参数 | 说明 |
|------|----------|------|
| `labels.list` | -- | 列出工作区标签 |
| `labels.list_by_project` | `project_id` | 列出项目可用的标签 |
| `labels.create` | `name` | 创建标签；`color` 为可选 |
| `labels.update` | `label_id` | 更新名称、颜色或描述 |
| `labels.delete` | `label_id` | 删除标签 |

CLI 提供 `sylvode labels list [--project <PROJECT>]`。

## 下一步

- [Issue 概述](./index) -- Issue 字段
- [工作流状态](./workflow) -- Issue 生命周期
- [Sprint 计划](./sprints) -- 将带标签的 Issue 组织到 Sprint 中
