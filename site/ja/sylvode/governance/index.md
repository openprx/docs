---
title: ガバナンスセンター
description: Sylvode のガバナンスセンターは、透明なチームの意思決定のために、提案、投票ルール、決定記録、信頼スコア、拒否権とエスカレーション、異議申し立て、影響レビュー、監査ログを提供します。
---

# ガバナンスセンター

ガバナンスセンターは、プロジェクト管理に構造化された意思決定をもたらします。提案、投票、決定記録、信頼スコア、拒否権とエスカレーション、異議申し立て、影響レビュー、監査ログを提供します。

## なぜガバナンスが必要なのか？

- **決定が文書化される。** 提案、投票、決定は保存され、ガバナンス操作は監査ログに記録されます。
- **ルールが明示される。** 各提案には、その投票ルールとレビューサイクルが明記されます。
- **権限が分散される。** 拒否権保持者は提案を止めることができ、提案の作成者はその拒否権を、ドメインの拒否権保持者による投票へエスカレーションできます。
- **参加は実績で重み付けされる。** プロジェクトとドメインごとの信頼スコアが、各投票者の投票の重みを決めます。

## ガバナンスモジュール

```mermaid
graph TB
    GOV["Governance Center"]
    GOV --> PROP["Proposals<br/>Draft · Open · Voting"]
    GOV --> VOTE["Voting<br/>Rules · Weighted tally"]
    GOV --> DEC["Decision Records"]
    GOV --> VETO["Veto & Escalation"]
    GOV --> TRUST["Trust Scores<br/>Levels · History · Appeals"]
    GOV --> AUDIT["Audit Logs"]

    PROP --> VOTE
    VOTE --> DEC
    VETO --> PROP
    TRUST --> VOTE
```

| モジュール | 説明 |
|--------|-------------|
| [提案](./proposals) | 提案の作成、議論、提出、投票 |
| [投票と決定](./voting) | 投票ルール、重み付き集計、決定記録、拒否権とエスカレーション |
| [信頼スコア](./trust-scores) | プロジェクトとドメインごとのユーザー別スコア、レベル、投票の重み、異議申し立て |
| 決定ドメイン | 提案、拒否権保持者、信頼スコアのスコープとなる、プロジェクトごとのドメイン |
| 影響レビュー | 参加者による決定後のレビュー |
| 監査ログ | ガバナンス操作の記録 |

Web UI には **Proposals**、**Governance**（**Config** と **Audit logs** を含む）、**Proposal templates**、**Impact reviews**、**Trust board**、**Decisions analytics** の各ページがあります。

## データベーステーブル

ガバナンスモジュールは、次のテーブルにデータを保存します。

| テーブル | 目的 |
|-------|---------|
| `proposals` | 提案レコード |
| `proposal_templates` | 再利用可能な提案テンプレート |
| `proposal_comments` | 提案に関するディスカッション |
| `proposal_issue_links` | 提案とイシューのリンク |
| `votes` | 個々の投票 |
| `decisions` | 決定記録 |
| `decision_domains` | 決定ドメイン |
| `decision_audit_reports` | 監査レポート |
| `governance_configs` | プロジェクトごとのガバナンス設定 |
| `governance_audit_logs` | ガバナンス操作ログ |
| `vetoers` | プロジェクトとドメインごとの拒否権を持つユーザー |
| `veto_events` | 拒否権とエスカレーション |
| `appeals` | 信頼スコアの変更に対する異議申し立て |
| `trust_scores` | 現在の信頼スコア |
| `trust_score_logs` | 信頼スコアの変更履歴 |
| `impact_reviews` | 影響レビュー |
| `impact_metrics` | 影響レビューのメトリクス |
| `review_participants` | 影響レビューの参加者 |
| `feedback_loop_links` | フィードバックループのリンク |

## API エンドポイント

すべてのパスは `/api/v1` からの相対パスです。

| カテゴリ | パス | 操作 |
|----------|-------|------------|
| 提案 | `/proposals`、`/proposals/{id}`、`/proposals/{id}/submit`、`/proposals/{id}/start-voting`、`/proposals/{id}/archive`、`/proposals/{id}/votes`、`/proposals/{id}/comments`、`/proposals/{id}/issues` | 作成、更新、提出、投票、コメント、イシューのリンク、アーカイブ |
| 拒否権 | `/proposals/{id}/veto`、`/proposals/{id}/veto/escalation`、`/proposals/{id}/veto/escalation/vote`、`/vetoers` | 拒否権の行使、取り下げ、エスカレーション、エスカレーションへの投票、拒否権保持者の管理 |
| 決定 | `/decisions`、`/decisions/{id}`、`/proposals/{id}/decision`、`/decisions/analytics` | 決定記録 |
| ガバナンス | `/governance/config`、`/governance/audit-logs` | プロジェクトごとの設定、監査ログ |
| 信頼スコア | `/trust-scores`、`/trust-scores/{user_id}`、`/trust-scores/{user_id}/history`、`/trust-scores/appeals` | スコア、履歴、異議申し立て |
| テンプレート | `/proposal-templates` | 提案テンプレート |
| 影響レビュー | `/proposals/{id}/impact-review`、`/impact-reviews` | 影響レビューと参加者 |
| ドメイン | `/projects/{project_id}/domains`、`/decision-domains` | 決定ドメイン |

全一覧は [エンドポイントリファレンス](../api/endpoints) を参照してください。

## MCP ツール

| ツール | 必須パラメータ | 説明 |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | 提案を一覧表示。任意で `status`、`proposal_type`、`domain` でフィルタ |
| `proposals.get` | `proposal_id` | 提案の詳細を取得 |
| `proposals.create` | `title`、`content`、`project_id` | 下書き状態で提案を作成 |
| `proposals.create_from_result` | `check_result_id` | チェック結果から提案を作成 |
| `check_results.create` | `project_id`、`title`、`summary` | 高リスク操作のチェック結果を記録 |
| `context.get_governance` | `project_id` | プロジェクトのガバナンスとワークフローのコンテキスト |

## 次のステップ

- [提案](./proposals) -- 提案の作成と管理
- [投票と決定](./voting) -- 投票ルールと決定
- [信頼スコア](./trust-scores) -- 信頼スコアの仕組み
