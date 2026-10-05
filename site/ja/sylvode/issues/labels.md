---
title: ラベル
description: Sylvodeで色分けされたラベルを使ってイシューを整理・分類します。ラベルはワークスペースに属し、そのすべてのプロジェクトのイシューで使用できます。
---

# ラベル

ラベルはイシューの分類とフィルタリングに使います。各ラベルには名前、色、任意の説明があります。ラベルは**ワークスペース**に属します。ワークスペース内のすべてのプロジェクトでラベルを使用でき、プロジェクトのラベル一覧を取得するとそのワークスペースのラベルが返されます。

## ラベルの作成

### APIから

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

`name` は必須で、`color` と `description` は任意です。

### MCPから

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

## ラベル体系の例

以下は提案であり、Sylvodeがラベルを自動作成することはありません。

### タイプ別

| ラベル | 色 | 説明 |
|-------|-------|-------------|
| `bug` | `#ef4444`（赤） | 何かが壊れている |
| `feature` | `#3b82f6`（青） | 新機能のリクエスト |
| `enhancement` | `#8b5cf6`（紫） | 既存機能の改善 |
| `documentation` | `#06b6d4`（シアン） | ドキュメントの更新 |
| `refactor` | `#f59e0b`（アンバー） | コードのリファクタリング |

### 優先度別

| ラベル | 色 | 説明 |
|-------|-------|-------------|
| `P0-critical` | `#dc2626`（赤） | 本番環境がダウン |
| `P1-high` | `#ea580c`（オレンジ） | 主要機能が壊れている |
| `P2-medium` | `#eab308`（黄） | 重大ではない問題 |
| `P3-low` | `#22c55e`（緑） | あると便利 |

## イシューへのラベル追加

### APIから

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

### MCPから

| ツール | 必須パラメータ | 説明 |
|------|---------------------|-------------|
| `work_items.add_label` | `work_item_id`, `label_id` | ラベルを1つ追加 |
| `work_items.add_labels` | `work_item_id`, `label_ids` | 複数のラベルを追加 |
| `work_items.remove_label` | `work_item_id`, `label_id` | ラベルを削除 |
| `work_items.list_labels` | `work_item_id` | イシューのラベルを一覧表示 |

## ラベルエンドポイント

| メソッド | エンドポイント | 説明 |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/labels` | ラベルを作成 |
| GET | `/api/v1/workspaces/{workspace_id}/labels` | ワークスペースのラベルを一覧表示 |
| GET | `/api/v1/projects/{project_id}/labels` | プロジェクトで使用できるラベルを一覧表示 |
| PUT | `/api/v1/labels/{id}` | ラベルを更新 |
| DELETE | `/api/v1/labels/{id}` | ラベルを削除 |
| GET | `/api/v1/issues/{issue_id}/labels` | イシューのラベルを一覧表示 |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | イシューにラベルを追加 |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | 複数のラベルを追加（`label_ids`） |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | イシューからラベルを削除 |

## ラベル管理のMCPツール

| ツール | 必須パラメータ | 説明 |
|------|---------------------|-------------|
| `labels.list` | -- | ワークスペースのラベルを一覧表示 |
| `labels.list_by_project` | `project_id` | プロジェクトで使用できるラベルを一覧表示 |
| `labels.create` | `name` | ラベルを作成。`color` は任意 |
| `labels.update` | `label_id` | 名前、色、説明を更新 |
| `labels.delete` | `label_id` | ラベルを削除 |

CLIでは `sylvode labels list [--project <PROJECT>]` を使用できます。

## 次のステップ

- [イシュー概要](./index) -- イシューのフィールド
- [ワークフロー状態](./workflow) -- イシューのライフサイクル
- [スプリント計画](./sprints) -- ラベル付きイシューをスプリントに整理
