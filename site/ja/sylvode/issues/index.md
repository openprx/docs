---
title: イシューと追跡
description: Sylvodeのイシュー（ワークアイテム）はコアの作業単位です。状態、優先度、担当者、スプリント、ラベル、コメントでタスク、バグ、機能を追跡します。
---

# イシューと追跡

イシュー（ワークアイテムとも呼ばれます）はSylvodeのコアの作業単位です。プロジェクト内のタスク、バグ、機能、その他あらゆる追跡可能な作業を表します。

## イシューフィールド

| フィールド | API名 | 必須 | 説明 |
|-------|----------|----------|-------------|
| タイトル | `title` | はい | 作業の短い説明 |
| 説明 | `description` | いいえ | より詳しい説明 |
| 状態 | `state` | いいえ | プロジェクトの有効なワークフローに含まれる状態（[ワークフロー](./workflow)を参照）。省略時はプロジェクトのデフォルト状態 |
| 優先度 | `priority` | いいえ | `low`、`medium`、`high`、`urgent` のいずれか。省略時は `medium` |
| 担当者 | `assignee_id` | いいえ | イシューを担当するユーザー（人間またはボット） |
| スプリント | `sprint_id` | いいえ | イシューが属するスプリント |
| 期日 | `due_at` | いいえ | 目標完了日 |
| ラベル | -- | いいえ | ラベル用エンドポイントで追加（[ラベル](./labels)を参照） |

## イシュー識別子

各イシューには、プロジェクトキーとプロジェクトごとの連番で構成される人間が読める識別子があります：

```
API-1, API-2, API-3, ...
FRONT-1, FRONT-2, ...
```

`GET /api/v1/issues/by-identifier/{identifier}` とMCPツール `work_items.get_by_identifier` で、識別子からイシューを検索できます。

## イシューの作成

### Web UIから

1. プロジェクトの **Issues** ビューを開きます。
2. イシューを作成し、タイトルと任意のフィールドを入力します。
3. 保存します。

### REST APIから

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

### MCPから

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

### CLIから

```bash
sylvode work-items create --project <project_uuid> --title "Implement user settings page" --state todo
```

## コメント

```bash
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"content": "Fixed in commit abc123. Ready for review."}'
```

コメントには `mentions`（ユーザーのUUID）を含めることができます。MCPツール `comments.create`、`comments.list`、`comments.delete`、および `sylvode comments list|create` からも利用できます。

## アクティビティフィード

変更はアクティビティフィードに記録され、イシュー単位、プロジェクト単位、ワークスペース単位で参照できます：

| エンドポイント | スコープ |
|----------|-------|
| `GET /api/v1/issues/{issue_id}/activities` | 1つのイシュー |
| `GET /api/v1/projects/{project_id}/activities` | 1つのプロジェクト |
| `GET /api/v1/workspaces/{workspace_id}/activities` | 1つのワークスペース |

## ファイルアップロード

`POST /api/v1/upload` は `file` フィールドを持つ `multipart/form-data` を受け付けます（最大50 MB）：

```bash
curl -X POST http://localhost:8081/api/v1/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@screenshot.png"
```

MCPからは、内容をbase64エンコードしてアップロードします：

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

受け付ける拡張子：`png`、`jpg`、`jpeg`、`gif`、`webp`、`mp4`、`webm`、`mov`、`avi`、`zip`、`gz`、`tar.gz`、`log`、`txt`、`pdf`、`json`、`csv`、`xml`。MCPツール `work_items.create`、`work_items.update`、`comments.create` は `attachments` 引数を受け付けます。

## 検索

`GET /api/v1/search` は、イシュー（タイトルと説明）、プロジェクト（名前、キー、説明）、コメントを、大文字小文字を区別しない部分文字列一致で検索します：

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/search?q=authentication&type=issue&limit=20"
```

`type` は `issue`、`project`、`comment` のいずれかで（省略時は3種類すべて）、`limit` のデフォルトは50、最大は100です。MCPツール `search.all` と `sylvode search <QUERY>` も同じ検索を使います。`work_items.search` は、呼び出し元がアクセスできるプロジェクト全体からワークアイテムを検索します。

## MCPツール

| ツール | 必須パラメータ | 説明 |
|------|---------------------|-------------|
| `work_items.list` | `project_id` | プロジェクト内のイシューを一覧表示（フィルタとページネーション対応） |
| `work_items.get` | `work_item_id` | UUIDでイシューを取得 |
| `work_items.get_by_identifier` | `identifier` | 識別子（例：`API-42`）でイシューを取得 |
| `work_items.create` | `project_id`, `title` | イシューを作成 |
| `work_items.update` | `work_item_id` | イシューを更新 |
| `work_items.delete` | `work_item_id` | イシューを削除 |
| `work_items.search` | `query` | イシューを検索 |
| `comments.create` | `work_item_id`, `content` | コメントを追加 |
| `comments.list` | `work_item_id` | コメントを一覧表示 |
| `comments.delete` | `comment_id` | コメントを削除 |
| `files.upload` | `filename`, `content_base64` | ファイルをアップロード |

## 次のステップ

- [ワークフロー状態](./workflow) -- イシューのライフサイクル
- [スプリント計画](./sprints) -- イシューをスプリントに整理
- [ラベル](./labels) -- イシューを分類
