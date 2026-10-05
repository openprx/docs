---
title: クイックスタート
description: "Sylvodeを起動し、最初の管理者を作成して、最初のワークスペース、プロジェクト、イシューを作成します。"
---

# クイックスタート

このガイドでは、Sylvodeを起動し、最初のワークスペース、プロジェクト、イシューを作成する手順を案内します。Docker Composeでの [インストール](./installation) を完了しており、APIが `http://localhost:8081`、Web UIが `http://localhost:3000` で公開されていることを前提としています。

## ステップ1：Sylvodeを起動する

リポジトリのディレクトリで次を実行します：

```bash
bash scripts/start.sh
```

スクリプトはAPI、MCPサーバー、フロントエンドが応答するまで待機し、サービスのURLと `docker compose ps` の出力を表示します。サービスの状態はいつでも再確認できます：

```bash
docker compose ps
```

## ステップ2：最初の管理者を作成する

Web UIにはログインページはありますが、サインアップページはありません。データベースにユーザーが1人も存在しない間は、`POST /api/v1/auth/register` が認証なしで最初のアカウントを作成し、システムの `admin` ロールを付与します：

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "name": "Admin",
    "password": "a-long-password"
  }'
```

`email`、`name`、`password` は必須で、パスワードは8文字以上である必要があります。

::: warning 開放されているのは最初のアカウントのみ
ユーザーが1人存在すると、同じエンドポイントはシステム管理者のBearerトークンを要求し、通常の `user` アカウントを作成するようになります。APIに他の誰かがアクセスできるようになる前に、最初のアカウントを作成してください。それ以降のアカウントは、管理者がWeb UIの **Admin → Users** で作成します。
:::

代わりにデータ入りのデモを使いたい場合は、`scripts/bootstrap-restaurant-demo.sh` がデモアカウント、ワークスペース、サンプルレコード付きの `restaurant_ordering_default` プロジェクト、ワークスペースのボットトークンを作成します。`OPENPR_DEMO_ALLOW_REMOTE=1` が設定されていない限り、ローカル以外のAPI URLは拒否されます。

## ステップ3：ログインしてワークスペースを作成する

`http://localhost:3000` を開き、ステップ2のアカウントでログインして、ワークスペースを作成します：

1. **Workspace** を開き、ワークスペースの作成を選択します。
2. 名前を入力します。スラッグは名前から生成され、編集できます。
3. 確定します。

ワークスペースは、プロジェクト、メンバー、ラベル、ボットトークンを格納する最上位のコンテナです。作成したユーザーがその **owner** になります。

## ステップ4：プロジェクトを作成する

ワークスペース内でプロジェクトを作成します：

1. 名前とプロジェクトキー（例：`API`）を入力します。キーには英大文字と数字のみ使用できます。
2. プロジェクトタイプを選択します。
3. 確定します。

イシューの識別子は、プロジェクトキーとプロジェクトごとの連番を組み合わせたものです（例：`API-1`、`API-2`）。

## ステップ5：イシューを作成する

プロジェクトを開き、タイトルと、必要に応じて説明、状態、優先度、担当者、期日を指定してイシューを作成します。イシューはREST APIからも作成できます：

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

`access_token` は `POST /api/v1/auth/login` から返されます（[認証](../api/authentication) を参照）。`state` を省略するとプロジェクトのデフォルト状態が使われ、`priority` を省略すると `medium` になります。

## ステップ6：カンバンボードを使う

プロジェクトの **Board** ビューを開きます。イシューはワークフローの状態ごとに1列ずつ並べられます。組み込みのワークフローでは次のとおりです：

| 列 | 状態 |
|--------|-------|
| Backlog | `backlog` |
| Todo | `todo` |
| In Progress | `in_progress` |
| Done | `done` |

プロジェクトでは代わりにカスタムワークフローを使うこともできます。[ワークフロー状態](../issues/workflow) を参照してください。

## ステップ7：チームメンバーを追加する

メンバーは既存のユーザーアカウントです。**Workspace → Members** を開き、ユーザーを検索してロールを選び、追加します。

| ロール | 割り当て方法 |
|------|--------------|
| `owner` | ワークスペースの作成者。ownerのロールは変更できない。 |
| `admin` | メンバーの追加時または編集時に選択する。adminはメンバーとワークスペース設定を管理する。 |
| `member` | メンバーの追加時または編集時に選択する。 |

正確なルールについては [メンバーと権限](../workspace/members) を参照してください。

## ステップ8：AIアシスタントを接続する（任意）

1. MCP stdioトランスポート用のボットトークンを作成します。ボットトークンは使用するトランスポートに紐付けられ、Web UIで作成したトークンはREST直接利用向けです。そのため、このトークンはワークスペースのownerまたはadminとしてAPIで作成してください：

   ```bash
   curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <access_token>" \
     -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
   ```

   レスポンスには生の `token` が一度だけ含まれるので、コピーしておきます。
2. トークンとワークスペースIDを、Sylvode設定ファイルの `[mcp]` セクションに記入します：

   ```toml
   [mcp]
   api_url = "http://localhost:8081"
   bot_token = "opr_your_token_here"
   workspace_id = "your-workspace-uuid"
   ```

3. MCPクライアントが、その設定ファイルを指定して `mcp-server` バイナリを起動するように設定します。Claude Desktopの場合：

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

`mcp-server` バイナリは環境変数を一切読み込まないため、`env` ブロックはありません。作業ディレクトリはクライアントが決めるため、絶対パスを使用してください。これでアシスタントはプロジェクトの一覧表示、イシューの作成、スプリントの管理、その他のMCPツールの呼び出しができるようになります。HTTPおよびSSEトランスポートについては [MCPサーバー](../mcp-server/) を参照してください。

## 次のステップ

- [ワークスペース管理](../workspace/) -- ワークスペース、プロジェクト、メンバー
- [イシューとワークフロー](../issues/) -- イシューのフィールドと状態
- [スプリント計画](../issues/sprints) -- スプリント
- [ガバナンスセンター](../governance/) -- 提案、投票、信頼スコア
- [APIリファレンス](../api/) -- REST API
- [MCPサーバー](../mcp-server/) -- MCPトランスポートとツール
- [CLI](../cli/) -- `sylvode` コマンドラインツール
