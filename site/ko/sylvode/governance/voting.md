---
title: 투표 및 결정
description: Sylvode의 투표 시스템은 제안별 투표 규칙, 신뢰 점수 기반 투표 가중치, 워커가 확정하는 결정 기록, 거부권과 에스컬레이션을 사용합니다.
---

# 투표 및 결정

투표는 거버넌스 제안의 결과를 결정합니다. 각 제안은 자신의 **투표 규칙**을 지정하고, 투표는 투표자의 신뢰 점수에 따라 가중되며, 투표 기간이 끝나면 워커가 투표를 확정하고 **결정**을 기록합니다.

## 투표 프로세스

1. 제안이 `voting` 상태에 들어갑니다. 작성자가 투표를 시작하거나, 토론 기간이 지난 뒤 워커가 상태를 옮깁니다([제안](./proposals#cycle-templates) 참조).
2. 참여자가 `yes`, `no` 또는 `abstain`으로 투표하며, 이유를 선택적으로 덧붙일 수 있습니다. 투표가 열려 있는 동안에는 투표를 철회할 수 있습니다.
3. 투표 기간이 지나면 워커가 표를 집계하고 투표 규칙을 적용하여 제안을 `approved` 또는 `rejected`로 설정합니다.
4. 결과와 함께 결정 기록이 생성됩니다.

투표 기간이 지난 뒤에 던진 표는 워커가 제안을 확정하기 전이라도 거부됩니다.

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

## 투표 규칙

| `voting_rule` | 승인 조건 |
|---------------|---------------|
| `simple_majority`(기본값) | 가중 찬성이 가중 반대보다 많음 |
| `absolute_majority` | 가중 찬성이 가중 찬성과 반대 합계의 67% 이상 |
| `consensus` | 가중 찬성이 가중 찬성과 반대 합계의 80% 이상 |

기권은 집계되지만 결과에는 가중 반영되지 않습니다. 찬성이나 반대 표가 하나도 없는 제안은 거부됩니다.

## 가중 투표

각 표는 투표자의 투표 가중치만큼 계산됩니다. 가중치는 제안의 프로젝트(및 도메인)에서의 투표자 신뢰 점수에서 가져오며, 0.5에서 2.0 사이입니다. 가중치가 산출되는 방식은 [신뢰 점수](./trust-scores)를 참조하세요.

## 거버넌스 설정 {#governance-configuration}

거버넌스 설정은 **프로젝트별로** 저장되며, `GET` / `PUT /api/v1/governance/config`(`project_id` 포함) 또는 **Governance → Config** 페이지에서 읽고 쓸 수 있습니다:

| 필드 | 설명 |
|-------|-------------|
| `review_required` | 불리언 리뷰 설정, 프로젝트의 거버넌스 컨텍스트에도 보고됨 |
| `auto_review_days` | 투표 종료 후 제안의 영향 리뷰 기한이 되는 일수(`>= 0`, 설정이 없으면 `30`) |
| `review_reminder_days` | 일 단위 리뷰 알림 설정(`>= 0`) |
| `audit_report_cron` | 감사 보고서 일정 |
| `trust_update_mode` | 신뢰 업데이트 모드, 최대 30자의 문자열 |
| `config` | 추가 JSON 설정 |

```bash
curl -X PUT http://localhost:8081/api/v1/governance/config \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"project_id": "<project_uuid>", "review_required": true, "auto_review_days": 7}'
```

투표 임계값은 설정 항목이 아닙니다. 임계값은 각 제안의 `voting_rule`과 `cycle_template`에서 결정됩니다.

## 결정 기록

워커가 투표를 확정하면 다음을 담은 **결정 기록**을 생성합니다:

- 제안
- 결과(`approved` 또는 `rejected`)
- 승인율
- 전체, 찬성, 반대, 기권 표 수
- 결정 시각

결정 기록을 수정하거나 삭제하는 엔드포인트는 없습니다.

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

## 거부권과 에스컬레이션 {#veto-and-escalation}

거부권자는 프로젝트와 결정 도메인별로 지정됩니다(`user_id`, `project_id`, `domain`과 함께 `POST /api/v1/vetoers`).

1. **거부권 행사.** 제안의 도메인 중 하나에 대한 거부권자가 `open` 또는 `voting` 상태인 제안에 이유와 함께 거부권을 행사합니다(`POST /api/v1/proposals/{id}/veto`). 제안은 `vetoed` 상태가 됩니다. 거부권자는 유효한 거부권을 철회할 수 있습니다(`DELETE`).
2. **에스컬레이션.** 제안 작성자만 유효한 거부권을 에스컬레이션할 수 있습니다(`POST /api/v1/proposals/{id}/veto/escalation`).
3. **에스컬레이션 투표.** 에스컬레이션 후 48시간 이내에 해당 거부권 도메인의 거부권자들이 거부권을 뒤집을지 유지할지 투표합니다(`{"overturn": true}` 또는 `false`와 함께 `POST /api/v1/proposals/{id}/veto/escalation/vote`). 그 도메인 거부권자의 3분의 2 이상이 뒤집기에 투표하면 거부권이 무효화되고, 제안은 투표 기간이 아직 열려 있으면 `voting`으로, 그렇지 않으면 `open`으로 돌아갑니다.

## 감사 로그

제안 및 설정 변경과 같은 거버넌스 작업은 행위자, 작업, 리소스, 이전 값과 새 값과 함께 `governance_audit_logs`에 기록됩니다:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/governance/audit-logs?project_id=<project_uuid>"
```

필터: `project_id`, `action`, `resource_type`, `actor_id`, `start_at`, `end_at`, 그리고 `page`와 `per_page`.

## 결정 도메인

결정 도메인은 프로젝트별로 제안을 분류합니다(예: "architecture" 또는 "process"). 거부권자와 신뢰 점수는 도메인 범위로 적용됩니다. 도메인은 `/api/v1/projects/{project_id}/domains`에서 관리합니다.

## 다음 단계

- [신뢰 점수](./trust-scores) -- 투표 가중치가 산출되는 방식
- [제안](./proposals) -- 제안 수명 주기
- [거버넌스 개요](./index) -- 모든 거버넌스 모듈
