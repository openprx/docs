---
title: ワークスペース管理
description: ワークスペースはSylvodeの最上位の組織単位です。ワークスペースの作成、設定、管理方法を説明します。
---

# ワークスペース管理

**ワークスペース**はSylvodeの最上位の組織単位です。各ワークスペースは独自のプロジェクト、メンバー、ラベル、ボットトークン、Webhook、ワークフローを持ち、ユーザーは複数のワークスペースに所属できます。

## ワークスペースの作成

ログイン後、**Workspace** を開き、次の項目を指定してワークスペースを作成します：

| フィールド | 必須 | 説明 |
|-------|----------|-------------|
| 名前 | はい | 表示名（例：「Engineering Team」） |
| スラッグ | はい | URLに使える識別子。Web UIでは名前から自動生成されます |

作成したユーザーがワークスペースの **owner** になります。

## ワークスペースの構造

```mermaid
graph TB
    WS["Workspace"]
    WS --> P1["Project A<br/>(key: PROJ)"]
    WS --> P2["Project B<br/>(key: API)"]
    WS --> M["Members<br/>owner · admin · member"]
    WS --> BOT["Bot tokens<br/>(opr_ prefix)"]
    WS --> WH["Webhooks"]
    WS --> WF["Workflows"]
    WS --> LB["Labels"]

    P1 --> I1["Issues"]
    P1 --> S1["Sprints"]
    P2 --> I2["Issues"]
    P2 --> S2["Sprints"]
```

ラベルはワークスペースごとに作成します。[ラベル](../issues/labels)を参照してください。

## ワークスペースのページ

Web UIでは、ワークスペースの管理機能が次のページにまとめられています：

- **Projects** -- ワークスペースのプロジェクト。[プロジェクト](./projects)を参照。
- **Members** -- 既存ユーザーの追加、ロールの変更、メンバーの削除、ボットトークンの管理。[メンバー](./members)を参照。
- **Webhooks** -- 外部連携用の送信Webhookエンドポイント。
- **Workflows** -- カスタムワークフロー状態。[ワークフロー状態](../issues/workflow)を参照。
- **Connections** -- ワークスペースのボットによる操作の記録（メタデータのみ）。
- **Flow** -- ワークスペースのFlowページ、ナビゲーター、Collections。
- **Settings** -- ワークスペースの名前変更（スラッグは読み取り専用で表示）または削除。

## APIアクセス

```bash
# List workspaces
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces

# Get workspace details
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>
```

| メソッド | エンドポイント | 説明 |
|--------|----------|-------------|
| POST | `/api/v1/workspaces` | ワークスペースを作成（`slug`、`name`） |
| GET | `/api/v1/workspaces` | ワークスペースを一覧表示 |
| GET | `/api/v1/workspaces/{id}` | ワークスペースを取得 |
| PUT | `/api/v1/workspaces/{id}` | `name` または `slug` を更新 |
| DELETE | `/api/v1/workspaces/{id}` | ワークスペースを削除 |

## Webhook {#webhooks}

ワークスペースのWebhookは、イベントをHTTPエンドポイントに配信します。配信には `X-Webhook-Signature: sha256=<hex>` でHMAC-SHA256の署名が付きます。Webhookは `/api/v1/workspaces/{workspace_id}/webhooks` で管理します。

Webhookが購読できるのは次の14イベントのみです。Webhookの作成時または更新時に、それ以外のイベント名はAPIによって拒否されます：

| 領域 | イベント |
|------|--------|
| イシュー | `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed` |
| コメント | `comment.created`, `comment.updated`, `comment.deleted` |
| ラベル | `label.added`, `label.removed` |
| スプリント | `sprint.started`, `sprint.completed` |
| AIタスク | `ai.task_completed`, `ai.task_failed` |

Web UIの **Webhooks** ページで選択できるのは `issue.created`、`issue.updated`、`comment.created` です。それ以外を購読するにはAPIを使用してください。各配信は1回だけ送信され、リクエストヘッダー、レスポンスステータス、ボディとともに記録されます。自動リトライはありません。配信記録は `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` で一覧表示できます。

すべての配信には、ヘッダー `Content-Type: application/json`、`User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`、`X-Webhook-Signature`、`X-Webhook-Event`、`X-Webhook-Delivery` が付与されます。プライベートアドレスや内部アドレスに解決されるエンドポイントは、[`[outbound]`](../configuration/#outbound-requests) に記載されていない限り拒否されます。[Sylvode Webhook](/ja/sylvode-webhook/) は、これらの配信を受信してエージェントにディスパッチするレシーバーです。

## MCPアクセス

MCPサーバーと `sylvode` CLI は、設定ファイルの `mcp.workspace_id` で指定されたワークスペース内で動作し、ボットトークンは自身のワークスペースでのみ機能します。`projects.list` などのMCPツールはそのワークスペースを対象に動作し、呼び出しごとにワークスペースを選ぶことはできません。

## 次のステップ

- [プロジェクト](./projects) -- ワークスペースでプロジェクトを作成・管理
- [メンバーと権限](./members) -- メンバー、ロール、ボットトークン
