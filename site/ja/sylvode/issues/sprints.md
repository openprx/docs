---
title: スプリント管理
description: Sylvodeのスプリントで、期間を区切ったイテレーションで作業を計画・追跡します。スプリントを作成し、イシューを割り当て、スプリントのステータスを進めます。
---

# スプリント管理

スプリントは、作業を整理・追跡するための期間を区切ったイテレーションです。各スプリントはプロジェクトに属し、名前、任意の日付、ステータスを持ちます。Web UIでは、スプリントはプロジェクトの **Cycles** ビューで管理します。

## スプリントの作成

### APIから

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/sprints \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Sprint 1",
    "start_date": "2026-03-24",
    "end_date": "2026-04-07"
  }'
```

### MCPから

```json
{
  "method": "tools/call",
  "params": {
    "name": "sprints.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "name": "Sprint 1",
      "start_date": "2026-03-24",
      "end_date": "2026-04-07"
    }
  }
}
```

## スプリントフィールド

| フィールド | API名 | 必須 | 説明 |
|-------|----------|----------|-------------|
| 名前 | `name` | はい | スプリント名（例：「Sprint 1」） |
| 説明 | `description` | いいえ | スプリントの目標やメモ |
| 開始日 | `start_date` | いいえ | スプリントの開始日 |
| 終了日 | `end_date` | いいえ | スプリントの終了日 |
| ステータス | `status` | いいえ | `planned`（デフォルト）、`active`、`completed`、`cancelled` のいずれか |

ステータスはスプリントの作成時または更新時に明示的に設定します。スプリントのステータスを `active` に変更するとWebhookイベント `sprint.started` が、`completed` に変更すると `sprint.completed` が発行されます。

## イシューのスプリントへの割り当て

イシューの `sprint_id` を設定します：

```bash
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"sprint_id": "<sprint_uuid>"}'
```

MCPツール `work_items.create` と `work_items.update` も `sprint_id` を受け付けます。

## スプリントエンドポイント

| メソッド | エンドポイント | 説明 |
|--------|----------|-------------|
| POST | `/api/v1/projects/{project_id}/sprints` | スプリントを作成 |
| GET | `/api/v1/projects/{project_id}/sprints` | プロジェクトのスプリントを一覧表示 |
| PUT | `/api/v1/sprints/{id}` | スプリントを更新（ステータスを含む） |
| DELETE | `/api/v1/sprints/{id}` | スプリントを削除 |

## スプリント計画のワークフロー

典型的なサイクル：

1. 開始日と終了日を指定して**スプリントを作成**します。作成直後は `planned` です。
2. **バックログを確認**し、含めるイシューに `sprint_id` を設定します。
3. スプリントのイシューに**優先度と担当者を設定**します。
4. ステータスを `active` にして**スプリントを開始**します。
5. ボードで**進捗を追跡**します。
6. ステータスを `completed` にして**スプリントを完了**します。

## MCPツール

| ツール | 必須パラメータ | 説明 |
|------|---------------------|-------------|
| `sprints.list` | `project_id` | プロジェクト内のスプリントを一覧表示 |
| `sprints.create` | `project_id`, `name` | スプリントを作成。`description`、`start_date`、`end_date`、`status` は任意 |
| `sprints.update` | `sprint_id` | 名前、日付、ステータスを更新 |
| `sprints.delete` | `sprint_id` | スプリントを削除 |

CLIでは `sylvode sprints list --project <PROJECT>` を使用できます。

## 次のステップ

- [ワークフロー状態](./workflow) -- イシューの状態
- [ラベル](./labels) -- イシューを分類
- [イシュー概要](./index) -- イシューのフィールド
