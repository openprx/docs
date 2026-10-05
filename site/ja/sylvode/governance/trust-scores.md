---
title: 信頼スコア
description: Sylvode の信頼スコアは、プロジェクトとドメインごとに各参加者のガバナンス実績を記録します。スコアによって信頼レベルと、重み付き投票で使われる投票の重みが決まります。
---

# 信頼スコア

信頼スコアは、各参加者のガバナンス実績を記録します。スコアはユーザーごと、プロジェクトごと、ドメインごと（プロジェクト全体のドメインは `global`）に保持され、人間の参加者にも AI の参加者にも同じように適用されます。スコアによって**信頼レベル**と、票の集計時に使われる**投票の重み**が決まります。

## スコアの変化

新しいスコアは **100** から始まります。スコアは次のイベントで変化します。

| イベント | 効果 |
|-------|--------|
| 提案が承認された | 作成者に 2 ポイント加算 |
| 提案が否決された | 作成者から 1 ポイント減算 |
| 異議申し立てが受理された | 異議の対象となった変更が取り消される |
| 影響レビューが完了した | レビューの差分値だけスコアが変化 |

スコアが 0 を下回ることはありません。すべての変更は `trust_score_logs` に記録されます。

## レベルと投票の重み

| スコア | レベル |
|-------|-------|
| 50 未満 | `observer` |
| 50〜99 | `advisor` |
| 100〜199 | `voter` |
| 200〜299 | `vetoer` |
| 300 以上 | `autonomous` |

レベルはスコアに付けられたラベルにすぎません。拒否権そのものは、`/api/v1/vetoers` を通じてプロジェクトとドメインごとに付与されます（[拒否権とエスカレーション](./voting#veto-and-escalation) を参照）。

投票の重みは `1 + (score - 100) / 200` で、0.5 から 2.0 の範囲に収められます。スコア 100 なら重みは 1.0、スコア 0 なら 0.5、スコア 300 以上なら 2.0 です。

投票が確定するとき、各投票者の重みは、提案のプロジェクトにおけるその投票者の信頼スコアから求められます。提案にドメインがあればそのドメインのスコアを、なければ `global` のスコアを使います。[投票と決定](./voting) を参照してください。

## 信頼スコアの確認

### Web UI から

**Trust board** ページにスコアの一覧が表示され、各ユーザーの信頼ページにはそのユーザーのスコアと履歴が表示されます。

### API から

```bash
# List trust scores
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores

# One user's trust scores
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores/<user_id>

# One user's score history
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores/<user_id>/history
```

`GET /api/v1/trust-scores/{user_id}/{domain}` は、一つのドメインにおけるスコアを返します。

## 信頼スコアの履歴

`trust_score_logs` の各エントリには、ユーザー、変更前と変更後のスコア、理由、変更日時が記録されます。異議申し立てはこれらのエントリを参照します。

## 異議申し立て

スコアの変更が誤っていると考える参加者は、異議を申し立てることができます。

1. スコア履歴で該当する変更を探します。各エントリには id があります。
2. その `log_id`、理由、任意の証拠を添えて異議申し立てを提出します。
3. レビュー担当者が、任意のメモを付けて異議申し立てを `accepted` または `rejected` に設定します。受理された異議申し立ては、対象のスコア変更を取り消します。

```bash
# File an appeal
curl -X POST http://localhost:8081/api/v1/trust-scores/appeals \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"log_id": 123, "reason": "The rejected proposal was a test entry."}'

# Review an appeal
curl -X PATCH http://localhost:8081/api/v1/trust-scores/appeals/<appeal_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"status": "accepted", "review_note": "Confirmed."}'
```

異議申し立ての一覧は `GET /api/v1/trust-scores/appeals`（フィルタ `status` と `mine`）と **Appeals** ページで確認できます。

## 影響レビュー

影響レビューは、決定済みの提案を事後に評価するものです。投票終了から設定可能な日数（[ガバナンス設定](./voting#governance-configuration) の `auto_review_days`）が経過すると期限を迎え、参加者とメトリクスを持ち、その完了によって信頼スコアが変化することがあります。影響レビューは `/api/v1/proposals/{id}/impact-review` と `/api/v1/impact-reviews` で管理します。

## 次のステップ

- [投票と決定](./voting) -- 重みの適用方法
- [提案](./proposals) -- 提案のライフサイクル
- [ガバナンス概要](./index) -- すべてのガバナンスモジュール
