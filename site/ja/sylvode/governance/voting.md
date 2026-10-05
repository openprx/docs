---
title: 投票と決定
description: Sylvode の投票システムは、提案ごとの投票ルール、信頼スコアに基づく投票の重み、ワーカーが確定させる決定記録、エスカレーション付きの拒否権を使用します。
---

# 投票と決定

投票はガバナンス提案の結果を決めます。各提案は自身の**投票ルール**を指定し、票は投票者の信頼スコアで重み付けされ、投票期間が終わるとワーカーが投票を確定して**決定**を記録します。

## 投票プロセス

1. 提案が `voting` に入ります。作成者が投票を開始したとき、または議論期間の後にワーカーが移行させたときです（[提案](./proposals#cycle-templates) を参照）。
2. 参加者は `yes`、`no`、`abstain` のいずれかで投票し、任意で理由を付けられます。投票受付中であれば票を取り下げることができます。
3. 投票期間が過ぎると、ワーカーが票を集計し、投票ルールを適用して、提案を `approved` または `rejected` に設定します。
4. 結果を含む決定記録が作成されます。

投票期間が過ぎた後の投票は、ワーカーがまだ提案を確定していなくても拒否されます。

```bash
# Cast a vote
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/votes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"choice": "yes", "reason": "Improves type safety"}'

# Withdraw your vote
curl -X DELETE http://localhost:8081/api/v1/proposals/<proposal_id>/votes/mine \
  -H "Authorization: Bearer <token>"
```

## 投票ルール

| `voting_rule` | 承認される条件 |
|---------------|---------------|
| `simple_majority`（デフォルト） | 重み付きの賛成が重み付きの反対より多い |
| `absolute_majority` | 重み付きの賛成が、重み付きの賛成と反対の合計の 67% 以上 |
| `consensus` | 重み付きの賛成が、重み付きの賛成と反対の合計の 80% 以上 |

棄権は数えられますが、結果の重み付け計算には含まれません。賛成票も反対票もない提案は否決されます。

## 重み付き投票

各票は投票者の投票の重みで数えられます。この重みは、提案のプロジェクト（およびドメイン）における投票者の信頼スコアから求められ、0.5 から 2.0 の範囲です。重みの算出方法は [信頼スコア](./trust-scores) を参照してください。

## ガバナンス設定 {#governance-configuration}

ガバナンス設定は**プロジェクトごと**に保存され、`GET` / `PUT /api/v1/governance/config`（`project_id` を指定）、または **Governance → Config** ページで読み書きします。

| フィールド | 説明 |
|-------|-------------|
| `review_required` | 真偽値のレビュー設定。プロジェクトのガバナンスコンテキストにも表示されます |
| `auto_review_days` | 投票終了から提案の影響レビューの期限が来るまでの日数（`>= 0`。設定が存在しない場合は `30`） |
| `review_reminder_days` | 日数で指定するレビューリマインダー設定（`>= 0`） |
| `audit_report_cron` | 監査レポートのスケジュール |
| `trust_update_mode` | 信頼スコアの更新モード。最大 30 文字の文字列 |
| `config` | 追加の JSON 設定 |

```bash
curl -X PUT http://localhost:8081/api/v1/governance/config \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"project_id": "<project_uuid>", "review_required": true, "auto_review_days": 7}'
```

投票のしきい値は設定項目ではありません。各提案の `voting_rule` と `cycle_template` によって決まります。

## 決定記録

ワーカーが投票を確定すると、次の内容を含む**決定記録**が作成されます。

- 提案
- 結果（`approved` または `rejected`）
- 承認率
- 総数、賛成、反対、棄権の各票数
- 決定日時

決定記録を編集または削除するエンドポイントはありません。

```bash
# List decisions
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/decisions

# Get a specific decision
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/decisions/<decision_id>

# The decision of one proposal
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/proposals/<proposal_id>/decision
```

## 拒否権とエスカレーション {#veto-and-escalation}

拒否権保持者は、プロジェクトと決定ドメインごとに付与されます（`user_id`、`project_id`、`domain` を指定して `POST /api/v1/vetoers`）。

1. **拒否権。** 提案のいずれかのドメインの拒否権保持者は、`open` または `voting` の提案に対し、理由を付けて拒否権を行使できます（`POST /api/v1/proposals/{id}/veto`）。提案は `vetoed` になります。拒否権保持者は有効な拒否権を取り下げることができます（`DELETE`）。
2. **エスカレーション。** 有効な拒否権をエスカレーションできるのは提案の作成者だけです（`POST /api/v1/proposals/{id}/veto/escalation`）。
3. **エスカレーション投票。** エスカレーションから 48 時間以内に、拒否権のドメインの拒否権保持者が、拒否権を覆すか維持するかを投票します（`{"overturn": true}` または `false` を指定して `POST /api/v1/proposals/{id}/veto/escalation/vote`）。そのドメインの拒否権保持者の 3 分の 2 以上が覆すことに投票すると、拒否権は覆され、提案は投票期間がまだ終わっていなければ `voting` に、終わっていれば `open` に戻ります。

## 監査ログ

提案や設定の変更などのガバナンス操作は、実行者、操作、リソース、変更前後の値とともに `governance_audit_logs` に記録されます。

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/governance/audit-logs?project_id=<project_uuid>"
```

フィルタ：`project_id`、`action`、`resource_type`、`actor_id`、`start_at`、`end_at`、および `page` と `per_page`。

## 決定ドメイン

決定ドメインは、プロジェクトごとに提案を分類します（例：「architecture」や「process」）。拒否権保持者と信頼スコアはドメイン単位でスコープされます。ドメインは `/api/v1/projects/{project_id}/domains` で管理します。

## 次のステップ

- [信頼スコア](./trust-scores) -- 投票の重みの算出方法
- [提案](./proposals) -- 提案のライフサイクル
- [ガバナンス概要](./index) -- すべてのガバナンスモジュール
