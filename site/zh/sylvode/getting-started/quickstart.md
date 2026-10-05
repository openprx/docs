---
title: 快速上手
description: 启动 Sylvode，创建首个管理员，并创建第一个工作区、项目和 Issue。
---

# 快速上手

本指南将带你启动 Sylvode，并创建第一个工作区、项目和 Issue。这里假设你已经用 Docker Compose 完成了[安装](./installation)，即 API 发布在 `http://localhost:8081`，Web 界面发布在 `http://localhost:3000`。

## 第一步：启动 Sylvode

在仓库目录下运行：

```bash
bash scripts/start.sh
```

脚本会等待 API、MCP 服务器和前端开始响应，然后打印各服务的 URL 以及 `docker compose ps` 的输出。之后你随时可以再次检查服务状态：

```bash
docker compose ps
```

## 第二步：创建首个管理员

Web 界面有登录页，但没有注册页。在数据库中还没有任何用户时，`POST /api/v1/auth/register` 无需认证即可创建首个账号，并赋予它系统 `admin` 角色：

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "name": "Admin",
    "password": "a-long-password"
  }'
```

`email`、`name` 和 `password` 均为必填，密码至少 8 个字符。

::: warning 只有首个账号是开放注册的
一旦存在任意一个用户，同一端点就要求提供系统管理员的 Bearer Token，并且只会创建普通的 `user` 账号。请在 API 对其他人可达之前创建首个账号。之后的账号由管理员在 Web 界面的 **Admin → Users** 中创建。
:::

如果想要一个预置数据的演示实例，可以运行 `scripts/bootstrap-restaurant-demo.sh`：它会创建一个演示账号、一个工作区、一个带示例记录的 `restaurant_ordering_default` 项目，以及一个工作区 Bot Token。除非设置了 `OPENPR_DEMO_ALLOW_REMOTE=1`，它会拒绝非本地的 API URL。

## 第三步：登录并创建工作区

打开 `http://localhost:3000`，用第二步的账号登录，然后创建工作区：

1. 打开 **Workspace**，选择创建工作区。
2. 输入名称。标识（slug）会根据名称自动生成，也可以修改。
3. 确认。

工作区是项目、成员、标签和 Bot Token 的顶级容器。创建它的用户会成为它的 **owner**。

## 第四步：创建项目

在工作区内创建项目：

1. 输入名称和项目键（例如 `API`）。项目键只能包含大写字母和数字。
2. 选择项目类型。
3. 确认。

Issue 标识符由项目键加上项目内的序号组成，例如 `API-1`、`API-2`。

## 第五步：创建 Issue

打开项目，创建一个 Issue，填写标题，并可选填描述、状态、优先级、负责人和截止日期。Issue 也可以通过 REST API 创建：

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{
    "title": "Set up CI pipeline",
    "state": "todo",
    "priority": "high"
  }'
```

`access_token` 由 `POST /api/v1/auth/login` 返回（参见[认证](../api/authentication)）。省略 `state` 时使用项目的默认状态；省略 `priority` 时为 `medium`。

## 第六步：使用看板

打开项目的 **Board** 视图。Issue 按工作流状态分列排列，每个状态一列。使用内置工作流时，各列为：

| 列 | 状态 |
|--------|-------|
| Backlog | `backlog` |
| Todo | `todo` |
| In Progress | `in_progress` |
| Done | `done` |

项目也可以改用自定义工作流；参见[工作流状态](../issues/workflow)。

## 第七步：添加团队成员

成员是已有的用户账号。打开 **Workspace → Members**，搜索用户，选择角色并添加。

| 角色 | 如何分配 |
|------|--------------|
| `owner` | 工作区的创建者。owner 的角色不能更改。 |
| `admin` | 在添加或编辑成员时选择。admin 可管理成员和工作区设置。 |
| `member` | 在添加或编辑成员时选择。 |

具体规则参见[成员与权限](../workspace/members)。

## 第八步：连接 AI 助手（可选）

1. 为 MCP stdio 传输创建一个 Bot Token。Bot Token 会绑定到使用它的传输方式，而在 Web 界面创建的 Token 用于直接调用 REST，因此请以工作区 owner 或 admin 身份通过 API 创建这个 Token：

   ```bash
   curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <access_token>" \
     -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
   ```

   响应中会包含一次原始 `token`，请复制保存。
2. 把 Token 和工作区 ID 写入 Sylvode 配置文件的 `[mcp]` 段：

   ```toml
   [mcp]
   api_url = "http://localhost:8081"
   bot_token = "opr_your_token_here"
   workspace_id = "your-workspace-uuid"
   ```

3. 让你的 MCP 客户端以该文件启动 `mcp-server` 二进制。以 Claude Desktop 为例：

   ```json
   {
     "mcpServers": {
       "sylvode": {
         "command": "/path/to/mcp-server",
         "args": ["serve", "--config", "/absolute/path/to/config/sylvode.toml"]
       }
     }
   }
   ```

`mcp-server` 二进制不读取任何环境变量，因此没有 `env` 块；由于工作目录由客户端决定，请使用绝对路径。之后 AI 助手就能列出项目、创建 Issue、管理 Sprint 并调用其他 MCP 工具。HTTP 和 SSE 传输参见 [MCP 服务器](../mcp-server/)。

## 下一步

- [工作区管理](../workspace/) -- 工作区、项目和成员
- [Issue 与工作流](../issues/) -- Issue 字段与状态
- [Sprint 计划](../issues/sprints) -- Sprint
- [治理中心](../governance/) -- 提案、投票和信任分
- [API 参考](../api/) -- REST API
- [MCP 服务器](../mcp-server/) -- MCP 传输方式与工具
- [CLI](../cli/) -- `sylvode` 命令行工具
