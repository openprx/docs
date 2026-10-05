---
title: プロジェクト管理
description: プロジェクトはワークスペース内でイシュー、スプリント、フォーム、ガバナンスを整理します。Sylvodeでのプロジェクトの作成と管理方法を説明します。
---

# プロジェクト管理

**プロジェクト**はワークスペース内に存在し、イシュー、スプリント、フォーム、リソース、ガバナンス提案を含みます。各プロジェクトには**キー**（例：`API`、`FRONT`、`OPS2`）があり、イシュー識別子のプレフィックスになります。

## プロジェクトの作成

ワークスペースで **Projects** を開き、プロジェクトを作成します：

| フィールド | 必須 | 説明 | 例 |
|-------|----------|-------------|---------|
| 名前 | はい | 表示名 | 「Backend API」 |
| キー | はい | 英大文字と数字のみ | 「API」 |
| プロジェクトタイプ | いいえ | `code_project` などのシナリオタイプ | `code_project` |
| 説明 | いいえ | プロジェクトの概要 | 「REST API and business logic」 |

イシュー識別子は、キーとプロジェクトごとの連番を組み合わせたものです：`API-1`、`API-2` など。

プロジェクトはシナリオテンプレート（`scenario_template_key`）から作成することもでき、その場合はテンプレートのワークフロー、フォーム、リソースがインストールされます。`GET /api/v1/scenario-templates` でテンプレートを一覧表示できます。

## プロジェクトビュー

Web UIでは、プロジェクトごとに次のビューが用意されています：

- **Issues** -- フィルタと検索を備えたリストビュー。
- **Board** -- ワークフロー状態ごとに1つのカラムを持つカンバンビュー。
- **Cycles** -- スプリント計画。[スプリント](../issues/sprints)を参照。
- **Forms** -- 汎用ビジネスフォームとそのレコード。

## APIリファレンス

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

| メソッド | エンドポイント | 説明 |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/projects` | プロジェクトを作成（`key`、`name`。任意で `description`、`type_key`、`type_settings`、`scenario_template_key`） |
| GET | `/api/v1/workspaces/{workspace_id}/projects` | プロジェクトを一覧表示 |
| GET | `/api/v1/projects/{id}` | プロジェクトを取得 |
| PUT | `/api/v1/projects/{id}` | プロジェクトを更新 |
| DELETE | `/api/v1/projects/{id}` | プロジェクトを削除 |
| GET | `/api/v1/export/project/{id}` | プロジェクトをエクスポート |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | プロジェクトをインポート |

## MCPツール

| ツール | 必須パラメータ | 説明 |
|------|---------------------|-------------|
| `projects.list` | -- | ボットのワークスペースのプロジェクトを一覧表示 |
| `projects.get` | `project_id` | プロジェクトの詳細を取得 |
| `projects.create` | `key`, `name` | プロジェクトを作成 |
| `projects.update` | `project_id` | 名前、キー、説明、タイプを更新 |
| `projects.delete` | `project_id` | プロジェクトを削除 |

`sylvode` CLI では `projects list`、`projects get <ID>`、`projects create --key <KEY> --name <NAME>` を使用できます。[CLI](../cli/)を参照してください。

## 次のステップ

- [イシュー](../issues/) -- プロジェクトでイシューを作成・管理
- [メンバー](./members) -- ワークスペースロール
