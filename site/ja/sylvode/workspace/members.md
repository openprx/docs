---
title: メンバーと権限
description: Sylvodeでワークスペースのメンバー、ロール、ボットトークンを管理します。ワークスペースロールはowner、admin、member。ボットトークンはread、write、adminの権限を持ち、1つのトランスポートに紐付きます。
---

# メンバーと権限

Sylvodeには2層のロールがあります：

- ユーザーアカウントの**システムロール**：`admin` または `user`。最初に作成されたアカウントが `admin` になります。システム管理者は **Admin → Users** でユーザーアカウントを管理します。
- 各メンバーシップの**ワークスペースロール**：`owner`、`admin`、`member` のいずれか。

## ワークスペースロール

| ロール | 割り当て方法 | できること |
|------|--------------------|----------------|
| **owner** | ワークスペースを作成したユーザー | adminができることすべてに加え、`admin` ロールの割り当てと変更。ownerのロールは変更できず、ownerを削除することもできません。 |
| **admin** | メンバーの追加時または編集時に選択 | メンバーの追加と削除、`member` ロールの変更、ボットトークンの作成と取り消し、ワークスペース設定の更新。adminは `admin` ロールを割り当てることも、他のadminを変更することもできません。 |
| **member** | メンバーの追加時または編集時に選択 | ワークスペースのプロジェクトでの作業。メンバーの追加や削除はできません。 |

## メンバーの追加

メンバーとして追加できるのは既存のユーザーアカウントです。Web UIにはメールによる招待機能はありません。**Workspace → Members** を開き、名前またはメールアドレスでユーザーを検索し、`admin` または `member` を選んで追加します。まだアカウントを持っていないユーザーは、先にシステム管理者が **Admin → Users** で作成する必要があります。

## メンバーの管理

メンバー一覧から、メンバーのロールを `admin` と `member` の間で変更したり（上記のルールに従います）、メンバーを削除したりできます。

## ユーザータイプ

ユーザーアカウントにはエンティティタイプがあります：

| タイプ | 説明 | 作成元 |
|------|-------------|------------|
| `human` | メールアドレスとパスワードでログインする人 | 最初の登録、またはシステム管理者 |
| `bot` | ボットトークンの背後にあるアイデンティティ | ボットトークンの作成 |

ボットトークンを作成すると、トークンの表示名を持つボットユーザーも作成されます。ボットユーザーはアクティビティフィードや監査ログに表示され、パスワードでログインすることはできません。

## ボットトークン {#bot-tokens}

ボットトークンを使うと、AIアシスタント、MCPサーバー、`sylvode` CLI、その他のツールからAPIを呼び出せます。各トークンは次の特徴を持ちます：

- `opr_` プレフィックスを持ち、作成時に一度だけ表示される
- 1つのワークスペースに属する
- **権限**を持つ：`read`（安全なHTTPメソッド）、`write`（安全でないメソッドを追加）、`admin`（ワークスペース管理者としても扱われる）。各権限はそれより前の権限を含み、デフォルトは `read`
- 1つの**トランスポートサーフェス**に紐付く：`rest`（デフォルト）、`mcp_http`、`mcp_sse`、`mcp_stdio`、`cli`、`cli_tools_call` のいずれか。作成時と異なるトランスポートで提示されたトークンはAPIによって拒否される
- 有効期限を設定できる

ボットトークンを作成・取り消しできるのは、ワークスペースのownerとadminのみです。

### ボットトークンの作成

Web UIでは、**Workspace → Members** で表示名と権限を指定してトークンを作成します。これらのトークンはデフォルトの `rest` サーフェスを使うため、REST APIを直接呼び出すためのものです。

MCPサーバーやCLI用には、APIからトークンを作成し、使用するサーフェスを選びます。stdio MCPクライアントには `mcp_stdio`、共有MCPサーバーのクライアントには `mcp_http` または `mcp_sse`、`sylvode` CLI には `cli` を指定します：

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token of a workspace owner or admin>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
```

レスポンスには生の `token` が一度だけ含まれます。すぐにコピーしてください。

### ボットトークンの使用

MCP stdioトランスポートまたはCLI用のトークンは、設定ファイルの `[mcp]` セクションに記載します：

```toml
[mcp]
bot_token = "opr_your_token_here"
workspace_id = "your-workspace-uuid"
```

共有HTTPまたはSSE MCPサーバーのクライアントは、自身のトークンを `Authorization: Bearer opr_...` で送信します。`rest` トークンはAPIに対して直接使用します：

```bash
curl -H "Authorization: Bearer opr_your_token_here" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

## APIリファレンス

| メソッド | エンドポイント | 説明 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | メンバーを一覧表示 |
| POST | `/api/v1/workspaces/{workspace_id}/members` | メンバーを追加（`user_id`、`role`） |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | メンバーのロールを変更（`role`） |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | メンバーを削除 |
| GET | `/api/v1/workspaces/{workspace_id}/users` | 追加するユーザーを検索（`search`、`limit`） |
| GET | `/api/v1/workspaces/{workspace_id}/bots` | ボットトークンを一覧表示 |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | ボットトークンを作成（`name`。任意で `permissions`、`transport_surface`、`expires_at`） |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | ボットトークンを取り消し |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | ボット操作の記録（メタデータのみ）を一覧表示 |

## MCPツール

| ツール | 説明 |
|------|-------------|
| `members.list` | ワークスペースのメンバーとそのロールを一覧表示 |
| `bot_operation_logs.list` | ボット操作の記録（メタデータのみ）を一覧表示 |

## 次のステップ

- [ワークスペース管理](./index) -- ワークスペースの設定
- [MCPサーバー](../mcp-server/) -- AIアシスタントでボットトークンを使用
