---
title: REST API 概要
description: "Sylvodeはワークスペース、プロジェクト、イシュー、ガバナンス、フォーム、Flowなどを扱うREST APIを/api/v1以下で公開しています。レスポンスエンベロープ、エラーコード、ページネーション、ヘルスチェックについて説明します。"
---

# REST API 概要

Sylvodeは**Rust**と**Axum**で構築されたREST APIを提供します。すべてのルートは`/api/v1`以下にあり、これに加えてバージョンなしの`/health`と`/ready`があります。リクエストとレスポンスはJSONで、リクエストはJWTアクセストークンまたはワークスペースのボットトークンで認証します。

## ベースURL

```
http://localhost:8081/api/v1
```

`8081`は同梱のcomposeスタックが公開するAPIポートであり、API自身のデフォルトのリッスンポートでもあります。フロントエンドのnginxが`/api`をAPIにプロキシするため、フロントエンド経由では同じAPIに`http://localhost:3000/api/v1`でアクセスできます。プロダクションデプロイメントでは通常、フロントエンドのURLを通じて公開します。

## レスポンスフォーマット

レスポンスは1種類のJSONエンベロープを使用します。

### 成功

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

### エラー

```json
{
  "code": 400,
  "message": "Detailed error description"
}
```

::: warning HTTPステータス
エラーはエンベロープ内で報告されます。APIレスポンスのHTTPステータスは成功時もエラー時も`200`なので、HTTPステータスではなく`code`を確認してください。
:::

エンベロープのエラーコード：

| コード | 意味 |
|------|---------|
| 400 | 不正なリクエスト（バリデーションエラー） |
| 401 | 未認証（トークンがないか無効） |
| 403 | 禁止（権限不足） |
| 404 | 見つからない |
| 409 | 競合（例：登録済みのメールアドレス） |
| 500 | 内部エラーまたはデータベースエラー |

Flowやその他の新しいエンドポイントは、エラーエンベロープに安定した`error_code`文字列と、必要に応じて`details`オブジェクトを追加します。

## APIカテゴリ

すべてのパスは`/api/v1`からの相対パスです：

| カテゴリ | パス | 説明 |
|----------|-------|-------------|
| [認証](./authentication) | `/auth/*` | 登録、ログイン、リフレッシュ、ログアウト、現在のユーザー |
| 管理 | `/admin/*` | ユーザー管理と統計（システム管理者） |
| ワークスペースとメンバー | `/workspaces`, `/workspaces/{id}/members`, `/workspaces/{id}/users` | ワークスペース、メンバー、ユーザー検索 |
| ボットトークン | `/workspaces/{id}/bots`, `/workspaces/{id}/bot-operation-logs` | ボットトークン管理と操作記録 |
| プロジェクト | `/workspaces/{id}/projects`, `/projects/{id}` | プロジェクトCRUD、リソース、コンテキスト、プラグイン |
| イシュー | `/projects/{id}/issues`, `/issues/{id}`, `/issues/by-identifier/{identifier}` | イシューCRUD、コメント、ラベル、アクティビティ |
| ボード | `/projects/{id}/board` | カンバンボードのデータ |
| ワークフロー | `/workspaces/{id}/workflows`, `/workflows/*`, `/workflow-states/*` | カスタムワークフロー |
| スプリント | `/projects/{id}/sprints`, `/sprints/{id}` | スプリントCRUD |
| ラベル | `/workspaces/{id}/labels`, `/labels/{id}` | ラベルCRUD |
| 検索 | `/search` | イシュー、プロジェクト、コメントを対象とした部分文字列検索 |
| ガバナンス | `/proposals/*`, `/decisions/*`, `/governance/*`, `/trust-scores/*`, `/vetoers`, `/impact-reviews/*`, `/proposal-templates/*` | ガバナンスセンター |
| AI | `/projects/{id}/ai-participants/*`, `/projects/{id}/ai/tasks`, `/ai/callbacks/*` | AI参加者、タスク、コールバック |
| フォーム | `/forms/*`, `/form-records/*`, `/form-views/*`, `/form-attachments/*` | 万能フォーム |
| Flow | `/workspaces/{id}/features/flow`, `/flow/*`, `/collab/*` | Flowオブジェクトとコラボレーション |
| ファイル | `/upload`, `/uploads/*` | ファイルのアップロードとダウンロード |
| Webhook | `/workspaces/{id}/webhooks/*` | Webhook CRUDと配信記録 |
| 通知 | `/notifications/*` | アプリ内通知 |

コアモジュールのエンドポイントについては[エンドポイントリファレンス](./endpoints)を参照してください。

## コンテンツタイプ

`POST`、`PUT`、`PATCH`リクエストは`Content-Type: application/json`を送信します。ただし、ファイルアップロードは`multipart/form-data`を使用します。

## ページネーション

ページネーション対応のリストエンドポイントは`page`と`per_page`を受け取ります：

```bash
curl "http://localhost:8081/api/v1/projects/<id>/issues?page=1&per_page=20" \
  -H "Authorization: Bearer <token>"
```

イシューの場合、`per_page`のデフォルトは15で、上限は100です。

## 検索

検索エンドポイントは、大文字と小文字を区別しない部分文字列マッチでイシュー、プロジェクト、コメントを検索します：

```bash
curl "http://localhost:8081/api/v1/search?q=authentication" \
  -H "Authorization: Bearer <token>"
```

## ヘルスチェック

次の2つのエンドポイントは認証を必要としません：

```bash
# Liveness: {"code":0,"message":"success","data":{"status":"ok","service":"api"}}
curl http://localhost:8081/health

# Readiness: pings the database
curl http://localhost:8081/ready
```

## 次のステップ

- [認証](./authentication) -- JWT認証とボットトークン
- [エンドポイントリファレンス](./endpoints) -- エンドポイント一覧
- [MCPサーバー](../mcp-server/) -- 140ツールを備えたAIフレンドリーなインターフェース
