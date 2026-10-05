---
title: Issue 与跟踪
description: Sylvode 的 Issue（工作项）是核心工作单元。通过状态、优先级、负责人、Sprint、标签和评论跟踪任务、Bug 和功能。
---

# Issue 与跟踪

Issue（也称为工作项）是 Sylvode 的核心工作单元。它们代表项目中的任务、Bug、功能或任何其他可跟踪的工作。

## Issue 字段

| 字段 | API 名称 | 必填 | 说明 |
|------|----------|------|------|
| 标题 | `title` | 是 | 工作的简短描述 |
| 描述 | `description` | 否 | 详细描述 |
| 状态 | `state` | 否 | 项目生效工作流中的某个状态（参阅 [工作流](./workflow)）；默认为项目的默认状态 |
| 优先级 | `priority` | 否 | `low`、`medium`、`high` 或 `urgent`；默认为 `medium` |
| 负责人 | `assignee_id` | 否 | 负责该 Issue 的用户，可以是人或 bot |
| Sprint | `sprint_id` | 否 | Issue 所属的 Sprint |
| 截止日期 | `due_at` | 否 | 目标完成日期 |
| 标签 | -- | 否 | 通过标签端点添加（参阅 [标签](./labels)） |

## Issue 标识符

每个 Issue 都有一个可读标识符，由项目键和项目内的序号组成：

```
API-1, API-2, API-3, ...
FRONT-1, FRONT-2, ...
```

`GET /api/v1/issues/by-identifier/{identifier}` 和 MCP 工具 `work_items.get_by_identifier` 可以按标识符查找 Issue。

## 创建 Issue

### 通过网页 UI

1. 打开项目的 **Issues** 视图。
2. 创建 Issue，填写标题和可选字段。
3. 保存。

### 通过 REST API

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Implement user settings page",
    "description": "Add a settings page where users can update their profile.",
    "state": "todo",
    "priority": "medium",
    "assignee_id": "<user_uuid>"
  }'
```

### 通过 MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Implement user settings page",
      "state": "todo",
      "priority": "medium"
    }
  }
}
```

### 通过 CLI

```bash
sylvode work-items create --project <project_uuid> --title "Implement user settings page" --state todo
```

## 评论

```bash
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"content": "Fixed in commit abc123. Ready for review."}'
```

评论可以携带 `mentions`（用户 UUID）。评论也可以通过 MCP 工具 `comments.create`、`comments.list` 和 `comments.delete`，以及 `sylvode comments list|create` 操作。

## 活动流

变更会记录在活动流中，可按 Issue、项目和工作区查看：

| 端点 | 范围 |
|------|------|
| `GET /api/v1/issues/{issue_id}/activities` | 单个 Issue |
| `GET /api/v1/projects/{project_id}/activities` | 单个项目 |
| `GET /api/v1/workspaces/{workspace_id}/activities` | 单个工作区 |

## 文件上传

`POST /api/v1/upload` 接受带 `file` 字段的 `multipart/form-data`，最大 50 MB：

```bash
curl -X POST http://localhost:8081/api/v1/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@screenshot.png"
```

也可以通过 MCP 上传，内容需经过 base64 编码：

```json
{
  "method": "tools/call",
  "params": {
    "name": "files.upload",
    "arguments": {
      "filename": "screenshot.png",
      "content_base64": "<base64_encoded_content>"
    }
  }
}
```

支持的扩展名：`png`、`jpg`、`jpeg`、`gif`、`webp`、`mp4`、`webm`、`mov`、`avi`、`zip`、`gz`、`tar.gz`、`log`、`txt`、`pdf`、`json`、`csv`、`xml`。MCP 工具 `work_items.create`、`work_items.update` 和 `comments.create` 接受 `attachments` 参数。

## 搜索

`GET /api/v1/search` 以不区分大小写的子串匹配方式搜索 Issue（标题和描述）、项目（名称、键和描述）以及评论：

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/search?q=authentication&type=issue&limit=20"
```

`type` 取值为 `issue`、`project` 或 `comment`（省略时三者都搜），`limit` 默认为 50，最大为 100。MCP 工具 `search.all` 和 `sylvode search <QUERY>` 使用同一套搜索；`work_items.search` 在调用方有权访问的所有项目中搜索工作项。

## MCP 工具

| 工具 | 必填参数 | 说明 |
|------|----------|------|
| `work_items.list` | `project_id` | 列出项目中的 Issue，支持筛选和分页 |
| `work_items.get` | `work_item_id` | 通过 UUID 获取 Issue |
| `work_items.get_by_identifier` | `identifier` | 通过标识符获取 Issue（如 `API-42`） |
| `work_items.create` | `project_id`, `title` | 创建 Issue |
| `work_items.update` | `work_item_id` | 更新 Issue |
| `work_items.delete` | `work_item_id` | 删除 Issue |
| `work_items.search` | `query` | 搜索 Issue |
| `comments.create` | `work_item_id`, `content` | 添加评论 |
| `comments.list` | `work_item_id` | 列出评论 |
| `comments.delete` | `comment_id` | 删除评论 |
| `files.upload` | `filename`, `content_base64` | 上传文件 |

## 下一步

- [工作流状态](./workflow) -- Issue 生命周期
- [Sprint 计划](./sprints) -- 将 Issue 组织到 Sprint 中
- [标签](./labels) -- 为 Issue 分类
