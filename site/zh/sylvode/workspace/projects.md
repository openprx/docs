---
title: 项目管理
description: 项目在工作区内组织 Issue、Sprint、表单和治理。了解如何在 Sylvode 中创建和管理项目。
---

# 项目管理

**项目**存在于工作区内，包含 Issue、Sprint、表单、资源和治理提案。每个项目有一个 **键**（例如 `API`、`FRONT`、`OPS2`），作为其 Issue 标识符的前缀。

## 创建项目

在工作区中打开 **Projects** 并创建项目：

| 字段 | 必填 | 说明 | 示例 |
|-------|----------|-------------|---------|
| 名称 | 是 | 显示名称 | "Backend API" |
| 键 | 是 | 只能包含大写字母和数字 | "API" |
| 项目类型 | 否 | 场景类型，例如 `code_project` | `code_project` |
| 描述 | 否 | 项目摘要 | "REST API and business logic" |

Issue 标识符由键和项目内的序号组成：`API-1`、`API-2`，依此类推。

项目也可以从场景模板（`scenario_template_key`）创建，模板会安装其工作流、表单和资源；`GET /api/v1/scenario-templates` 列出所有场景模板。

## 项目视图

Web 界面为每个项目提供以下视图：

- **Issues** -- 列表视图，支持筛选和搜索。
- **Board** -- 看板视图，每个工作流状态一列。
- **Cycles** -- Sprint 计划。参见 [Sprint](../issues/sprints)。
- **Forms** -- 万能业务表单及其记录。

## API 参考

```bash
# List projects in a workspace
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects

# Create a project
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/projects \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"name": "Backend API", "key": "API"}'

# Get a project
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/projects/<project_id>
```

| 方法 | 端点 | 说明 |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/projects` | 创建项目（`key`、`name`；可选 `description`、`type_key`、`type_settings`、`scenario_template_key`） |
| GET | `/api/v1/workspaces/{workspace_id}/projects` | 列出项目 |
| GET | `/api/v1/projects/{id}` | 获取项目 |
| PUT | `/api/v1/projects/{id}` | 更新项目 |
| DELETE | `/api/v1/projects/{id}` | 删除项目 |
| GET | `/api/v1/export/project/{id}` | 导出项目 |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | 导入项目 |

## MCP 工具

| 工具 | 必需参数 | 说明 |
|------|---------------------|-------------|
| `projects.list` | -- | 列出 Bot 所在工作区的项目 |
| `projects.get` | `project_id` | 获取项目详情 |
| `projects.create` | `key`, `name` | 创建项目 |
| `projects.update` | `project_id` | 更新名称、键、描述或类型 |
| `projects.delete` | `project_id` | 删除项目 |

`sylvode` CLI 提供 `projects list`、`projects get <ID>` 和 `projects create --key <KEY> --name <NAME>`；参见 [CLI](../cli/)。

## 下一步

- [Issue](../issues/) -- 在项目内创建和管理 Issue
- [成员](./members) -- 工作区角色
