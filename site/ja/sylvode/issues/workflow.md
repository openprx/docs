---
title: ワークフロー状態
description: Sylvodeのイシューはワークフローに従います。組み込みの状態、カスタムワークフロー、有効なワークフローの解決方法、カンバンボードについて説明します。
---

# ワークフロー状態

Sylvodeのすべてのイシューには、ワークフロー内の位置を表す**状態**があります。カンバンボードには状態ごとに1つのカラムが表示されます。

Sylvodeには4つの状態からなる組み込みのシステムワークフローが用意されており、カスタムワークフローもサポートしています。プロジェクトに適用されるワークフロー（**有効なワークフロー**）は、プロジェクト、ワークスペース、システムデフォルトの順に解決されます。

## 組み込みの状態

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> DN["Done"]
```

| 状態 | キー | カテゴリ | 初期状態 | 終了状態 |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `active` | はい | いいえ |
| Todo | `todo` | `active` | いいえ | いいえ |
| In Progress | `in_progress` | `active` | いいえ | いいえ |
| Done | `done` | `done` | いいえ | はい |

システムデフォルトのワークフローは変更できません。状態を変更するには、カスタムワークフローを作成してください。このワークフローの `done` カテゴリは、それを作成するマイグレーションによって設定されます。自分で作成する状態では、[カスタムワークフロー](#custom-workflows) に記載されたカテゴリから選択します。

## 状態の変更

APIがチェックするのは、新しい状態がプロジェクトの有効なワークフローに含まれているかどうかだけです。どの状態からどの状態へ移れるかは制限されておらず、任意の状態から任意の状態に設定できます。

有効なワークフローに含まれない状態を送信すると、リクエストは拒否され、`code` が `400` で、許可される状態を列挙したメッセージ（`state must be one of: ...`）を含むエラーエンベロープが返されます。

## カスタムワークフロー {#custom-workflows}

プロジェクトの有効なワークフローは次の順序で解決されます：

```
Project workflow  >  Workspace workflow  >  System default
```

ワークフローはワークスペースごとに作成し、プロジェクトに割り当てます。REST APIには、ワークスペース全体にワークフローを割り当てるエンドポイントはありません。カスタムワークフローは `workflows` テーブルと `workflow_states` テーブル（マイグレーション `0024_workflow_config.sql`）に保存されます。

各状態には次のプロパティがあります：

| フィールド | タイプ | 説明 |
|-------|------|-------------|
| `key` | string | 機械可読な識別子（例：`in_review`）。ワークフロー内で一意 |
| `display_name` | string | 人間が読める名前（例：「In Review」） |
| `category` | string | `unstarted`、`active`、`completed`、`cancelled` のいずれか（デフォルトは `active`） |
| `position` | integer | 表示順。ワークフロー内で一意 |
| `color` | string | 状態バッジの色 |
| `is_initial` | boolean | 新しいイシューのデフォルト状態かどうか |
| `is_terminal` | boolean | この状態が完了を表すかどうか |

### APIでカスタムワークフローを作成する

**ステップ1 -- ワークスペースにワークフローを作成：**

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/workflows \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Engineering Flow",
    "description": "Adds review and QA states"
  }'
```

**ステップ2 -- ワークフローに状態を追加：**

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

**ステップ3 -- ワークフローをプロジェクトに割り当て：**

```bash
curl -X PUT http://localhost:8081/api/v1/projects/<project_id>/workflow \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"workflow_id": "<workflow_id>"}'
```

`"workflow_id": null` を送信するとプロジェクト独自のワークフローが解除され、再びワークスペースまたはシステムのワークフローが適用されます。

### ワークフローエンドポイント

| メソッド | エンドポイント | 説明 |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/workflows` | ワークフローを作成（`name`、任意で `description`） |
| GET | `/api/v1/workspaces/{workspace_id}/workflows` | ワークフローを一覧表示 |
| GET / PUT / DELETE | `/api/v1/workflows/{workflow_id}` | ワークフローの取得・更新・削除 |
| GET / POST | `/api/v1/workflows/{workflow_id}/states` | 状態の一覧表示・追加 |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | 状態の並べ替え（`state_ids`） |
| PUT / DELETE | `/api/v1/workflow-states/{state_id}` | 状態の更新・削除 |
| PUT | `/api/v1/projects/{project_id}/workflow` | ワークフローをプロジェクトに割り当て（`workflow_id`） |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | プロジェクトの有効なワークフローを取得 |

Web UIでは **Workspace → Workflows** でワークフローを管理します。

### 例：6状態のエンジニアリングワークフロー

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> IR["In Review"]
    IR --> QA["QA"]
    QA --> DN["Done"]
```

| 状態 | キー | カテゴリ | 初期状態 | 終了状態 |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `unstarted` | はい | いいえ |
| Todo | `todo` | `unstarted` | いいえ | いいえ |
| In Progress | `in_progress` | `active` | いいえ | いいえ |
| In Review | `in_review` | `active` | いいえ | いいえ |
| QA | `qa` | `active` | いいえ | いいえ |
| Done | `done` | `completed` | いいえ | はい |

## カンバンボード

プロジェクトの **Board** ビューには、有効なワークフローの状態ごとに1つのカラムが状態の順に並び、イシューがカードとして表示されます。`GET /api/v1/projects/{project_id}/board` はボードのデータを返します。

## APIで状態を更新する

```bash
# Move an issue to "in_progress"
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"state": "in_progress"}'
```

## MCPで状態を更新する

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

## 優先度レベル

| 優先度 | 値 |
|----------|-------|
| 低 | `low` |
| 中 | `medium`（デフォルト） |
| 高 | `high` |
| 緊急 | `urgent` |

## 次のステップ

- [スプリント計画](./sprints) -- イシューをスプリントに整理
- [ラベル](./labels) -- イシューを分類
- [イシュー概要](./index) -- イシューのフィールド
