---
title: 신뢰 점수
description: "Sylvode의 신뢰 점수는 프로젝트와 도메인별로 각 참여자의 거버넌스 이력을 추적합니다. 점수는 신뢰 레벨과 가중 투표에 쓰이는 투표 가중치를 결정합니다."
---

# 신뢰 점수

신뢰 점수는 각 참여자의 거버넌스 이력을 기록합니다. 점수는 사용자별, 프로젝트별, 도메인별로 관리되며(`global`은 프로젝트 전체 도메인), 사람 참여자와 AI 참여자 모두에게 동일하게 적용됩니다. 점수는 **신뢰 레벨**과 투표 집계에 쓰이는 **투표 가중치**를 결정합니다.

## 점수 변동 방식

새 점수는 **100**에서 시작합니다. 점수는 다음 이벤트에서 변동됩니다:

| 이벤트 | 효과 |
|-------|--------|
| 제안이 승인됨 | 작성자가 2점 획득 |
| 제안이 거부됨 | 작성자가 1점 감점 |
| 이의 신청이 수락됨 | 이의 신청된 변동이 취소됨 |
| 영향 검토가 완료됨 | 검토의 변동값만큼 점수 변동 |

점수는 0 아래로 내려가지 않습니다. 모든 변동은 `trust_score_logs`에 기록됩니다.

## 레벨과 투표 가중치

| 점수 | 레벨 |
|-------|-------|
| 50 미만 | `observer` |
| 50~99 | `advisor` |
| 100~199 | `voter` |
| 200~299 | `vetoer` |
| 300 이상 | `autonomous` |

레벨은 점수에 붙는 이름일 뿐이며, 거부권 자체는 `/api/v1/vetoers`를 통해 프로젝트와 도메인별로 부여됩니다([거부권과 에스컬레이션](./voting#veto-and-escalation) 참조).

투표 가중치는 `1 + (score - 100) / 200`이며, 0.5~2.0 범위로 제한됩니다. 점수 100은 가중치 1.0, 점수 0은 0.5, 점수 300 이상은 2.0이 됩니다.

투표가 집계될 때 각 투표자의 가중치는 제안이 속한 프로젝트에서의 신뢰 점수로 조회합니다. 제안에 도메인이 있으면 해당 도메인의 점수를, 없으면 `global` 점수를 사용합니다. [투표 및 결정](./voting)을 참조하세요.

## 신뢰 점수 조회

### 웹 UI를 통해

**신뢰 보드** 페이지에서 점수 목록을 볼 수 있으며, 각 사용자의 신뢰 페이지에는 해당 사용자의 점수와 이력이 표시됩니다.

### API를 통해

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

`GET /api/v1/trust-scores/{user_id}/{domain}`은 한 도메인의 점수를 반환합니다.

## 신뢰 점수 이력

`trust_score_logs`의 각 항목에는 사용자, 이전 점수와 새 점수, 사유, 변동 시각이 기록됩니다. 이의 신청은 이 항목을 참조합니다.

## 이의 신청

점수 변동이 잘못되었다고 생각하는 참여자는 이의를 신청할 수 있습니다:

1. 점수 이력에서 해당 변동을 찾습니다. 각 항목에는 id가 있습니다.
2. 해당 `log_id`, 사유, 선택적 증거와 함께 이의 신청을 제출합니다.
3. 검토자가 선택적 메모와 함께 이의 신청을 `accepted` 또는 `rejected`로 설정합니다. 수락된 이의 신청은 해당 점수 변동을 취소합니다.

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

이의 신청 목록은 `GET /api/v1/trust-scores/appeals`(필터 `status`, `mine`)와 **이의 신청** 페이지에서 조회합니다.

## 영향 검토

영향 검토는 결정된 제안을 사후에 평가합니다. 투표 종료 후 설정 가능한 일수가 지나면 검토 기한이 되며(`auto_review_days`, [거버넌스 설정](./voting#governance-configuration) 참조), 참여자와 지표를 가지고, 검토 완료 시 신뢰 점수가 변동될 수 있습니다. 영향 검토는 `/api/v1/proposals/{id}/impact-review`와 `/api/v1/impact-reviews` 아래에서 관리합니다.

## 다음 단계

- [투표 및 결정](./voting) -- 가중치가 적용되는 방식
- [제안](./proposals) -- 제안 생명주기
- [거버넌스 개요](./index) -- 모든 거버넌스 모듈
