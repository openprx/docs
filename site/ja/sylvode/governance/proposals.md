---
title: 提案
description: Sylvode でガバナンス提案を作成、議論、提出、投票します。提案タイプ、サイクルテンプレート、テンプレート、コメント、リンクされたイシューについて説明します。
---

# 提案

提案は、Sylvode におけるガバナンス決定の入り口です。提案はチームの意見を必要とする変更や決定を記述し、下書きから投票を経て決定に至るまで、決められたライフサイクルを進みます。

## 提案のライフサイクル

```mermaid
graph LR
    DRAFT["draft"] -->|submit| OPEN["open"]
    OPEN -->|start-voting or discussion window ends| VOTING["voting"]
    VOTING -->|voting window ends| APPROVED["approved"]
    VOTING -->|voting window ends| REJECTED["rejected"]
    OPEN -->|veto| VETOED["vetoed"]
    VOTING -->|veto| VETOED
```

| ステータス | その状態になる条件 |
|--------|---------------------------|
| `draft` | 作成された状態。編集できるのは下書きだけです。 |
| `open` | 作成者が提出した状態（`POST /proposals/{id}/submit`）。議論期間が始まります。 |
| `voting` | 作成者が投票を開始する（`POST /proposals/{id}/start-voting`）か、議論期間が過ぎた時点でワーカーが移行させます。 |
| `approved` / `rejected` | 投票期間が過ぎると、ワーカーが投票を確定し、決定を記録します。 |
| `vetoed` | 提案が `open` または `voting` の間に、提案のいずれかのドメインの拒否権保持者が拒否権を行使した状態。 |
| `archived` | 作成者または管理者がアーカイブした状態（`POST /proposals/{id}/archive`）。 |

### サイクルテンプレート {#cycle-templates}

サイクルテンプレートは、議論期間と投票期間を設定します。

| `cycle_template` | 議論 | 投票 |
|------------------|-----------:|-------:|
| `rapid` | 1 時間 | 1 時間 |
| `fast` | 24 時間 | 24 時間 |
| `standard` | 72 時間 | 48 時間 |
| `critical` | 168 時間 | 72 時間 |

指定しない場合のデフォルトは提案タイプによって決まります。`architecture` と `resource` は `standard`、`governance` は `critical`、それ以外は `rapid` です。

## 提案の作成

### Web UI から

**Proposals** を開き、タイトル、タイプ、内容、ドメインを指定して新しい提案を作成します。

### API から

```bash
curl -X POST http://localhost:8081/api/v1/proposals \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Adopt TypeScript for frontend modules",
    "proposal_type": "architecture",
    "content": "Migrate frontend modules from JavaScript to TypeScript for better type safety.",
    "domains": ["frontend"],
    "voting_rule": "simple_majority"
  }'
```

| フィールド | 必須 | 値 |
|-------|----------|--------|
| `title` | はい | -- |
| `proposal_type` | はい | `feature`、`architecture`、`priority`、`resource`、`governance`、`bugfix` |
| `content` | はい | 提案の本文 |
| `domains` | はい | 少なくとも 1 つの決定ドメイン |
| `voting_rule` | いいえ | `simple_majority`（デフォルト）、`absolute_majority`、`consensus` |
| `cycle_template` | いいえ | `rapid`、`fast`、`standard`、`critical` |
| `template_id` | いいえ | フィールドの値を埋めるための提案テンプレート |
| `workspace_id` | いいえ | テンプレートや作成者が所属する唯一のワークスペースから推定できない場合にのみ必要 |

### MCP から

```json
{
  "method": "tools/call",
  "params": {
    "name": "proposals.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Adopt TypeScript for frontend modules",
      "content": "Migrate frontend modules from JavaScript to TypeScript."
    }
  }
}
```

## 提案テンプレート

テンプレートは、プロジェクトごとに提案の形式を標準化します。テンプレートは `name`、任意の `description` と `template_type`、JSON 形式の `content`、そして `is_default` / `is_active` フラグを持ちます。テンプレートは `/api/v1/proposal-templates` と **Proposal templates** ページで管理します。無効なテンプレートは提案の作成に使用できません。

## 提案をイシューにリンク

`issue_id` を指定して `POST /api/v1/proposals/{id}/issues` を呼ぶと、イシューが提案にリンクされます。`GET` でリンクされたイシューを一覧表示し、`DELETE /api/v1/proposals/{proposal_id}/issues/{issue_id}` でリンクを削除します。リンクは `proposal_issue_links` に保存されます。

## 提案コメント

各提案には、イシューのコメントとは別に独自のディスカッションスレッドがあります。コメントは `content` と `comment_type`（`support`、`concern`、`objection`、`amendment`、`general` のいずれか）を持ちます。

```bash
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"comment_type": "concern", "content": "What about the build time?"}'
```

## MCP ツール

| ツール | 必須パラメータ | 説明 |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | 提案を一覧表示。任意で `status`、`proposal_type`、`domain` でフィルタ |
| `proposals.get` | `proposal_id` | 提案の詳細を取得 |
| `proposals.create` | `title`、`content`、`project_id` | 下書き状態で提案を作成 |
| `proposals.create_from_result` | `check_result_id` | チェック結果から提案を作成 |

## 次のステップ

- [投票と決定](./voting) -- 投票の集計方法と決定の記録
- [信頼スコア](./trust-scores) -- 信頼スコアが投票の重みを決める仕組み
- [ガバナンス概要](./index) -- すべてのガバナンスモジュール
