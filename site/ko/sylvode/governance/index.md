---
title: 거버넌스 센터
description: Sylvode의 거버넌스 센터는 투명한 팀 의사결정을 위해 제안, 투표 규칙, 결정 기록, 신뢰 점수, 거부권과 에스컬레이션, 이의 신청, 영향 리뷰, 감사 로그를 제공합니다.
---

# 거버넌스 센터

거버넌스 센터는 프로젝트 관리에 구조화된 의사결정을 도입합니다. 제안, 투표, 결정 기록, 신뢰 점수, 거부권과 에스컬레이션, 이의 신청, 영향 리뷰, 감사 로그를 제공합니다.

## 거버넌스가 필요한 이유

- **결정이 문서화됩니다.** 제안, 투표, 결정이 저장되며, 거버넌스 작업은 감사 로그에 기록됩니다.
- **규칙이 명시적입니다.** 각 제안은 자신의 투표 규칙과 리뷰 주기를 지정합니다.
- **권한이 분산됩니다.** 거부권자는 제안을 멈출 수 있고, 제안 작성자는 거부권을 해당 도메인 거부권자들의 투표로 에스컬레이션할 수 있습니다.
- **참여는 실적에 따라 가중됩니다.** 프로젝트와 도메인별 신뢰 점수가 각 투표자의 투표 가중치를 정합니다.

## 거버넌스 모듈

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

| 모듈 | 설명 |
|--------|-------------|
| [제안](./proposals) | 제안 생성, 토론, 제출, 투표 |
| [투표 및 결정](./voting) | 투표 규칙, 가중 집계, 결정 기록, 거부권과 에스컬레이션 |
| [신뢰 점수](./trust-scores) | 프로젝트와 도메인별 사용자 점수, 레벨, 투표 가중치, 이의 신청 |
| 결정 도메인 | 제안, 거부권자, 신뢰 점수의 범위가 되는 프로젝트별 도메인 |
| 영향 리뷰 | 참여자가 함께하는 결정 이후 리뷰 |
| 감사 로그 | 거버넌스 작업 기록 |

웹 UI에는 **Proposals**, **Governance**(**Config** 및 **Audit logs** 포함), **Proposal templates**, **Impact reviews**, **Trust board**, **Decisions analytics** 페이지가 있습니다.

## 데이터베이스 테이블

거버넌스 모듈은 다음 테이블에 데이터를 저장합니다:

| 테이블 | 용도 |
|-------|---------|
| `proposals` | 제안 기록 |
| `proposal_templates` | 재사용 가능한 제안 템플릿 |
| `proposal_comments` | 제안에 대한 토론 |
| `proposal_issue_links` | 제안과 이슈 간의 링크 |
| `votes` | 개별 투표 |
| `decisions` | 결정 기록 |
| `decision_domains` | 결정 도메인 |
| `decision_audit_reports` | 감사 보고서 |
| `governance_configs` | 프로젝트별 거버넌스 설정 |
| `governance_audit_logs` | 거버넌스 작업 로그 |
| `vetoers` | 프로젝트와 도메인별 거부권을 가진 사용자 |
| `veto_events` | 거부권 행사 및 에스컬레이션 |
| `appeals` | 신뢰 점수 변동에 대한 이의 신청 |
| `trust_scores` | 현재 신뢰 점수 |
| `trust_score_logs` | 신뢰 점수 변동 이력 |
| `impact_reviews` | 영향 리뷰 |
| `impact_metrics` | 영향 리뷰 지표 |
| `review_participants` | 영향 리뷰 참여자 |
| `feedback_loop_links` | 피드백 루프 링크 |

## API 엔드포인트

모든 경로는 `/api/v1` 기준 상대 경로입니다:

| 분류 | 경로 | 작업 |
|----------|-------|------------|
| 제안 | `/proposals`, `/proposals/{id}`, `/proposals/{id}/submit`, `/proposals/{id}/start-voting`, `/proposals/{id}/archive`, `/proposals/{id}/votes`, `/proposals/{id}/comments`, `/proposals/{id}/issues` | 생성, 수정, 제출, 투표, 댓글, 이슈 연결, 보관 |
| 거부권 | `/proposals/{id}/veto`, `/proposals/{id}/veto/escalation`, `/proposals/{id}/veto/escalation/vote`, `/vetoers` | 거부권 행사, 철회, 에스컬레이션, 에스컬레이션 투표, 거부권자 관리 |
| 결정 | `/decisions`, `/decisions/{id}`, `/proposals/{id}/decision`, `/decisions/analytics` | 결정 기록 |
| 거버넌스 | `/governance/config`, `/governance/audit-logs` | 프로젝트별 설정, 감사 로그 |
| 신뢰 점수 | `/trust-scores`, `/trust-scores/{user_id}`, `/trust-scores/{user_id}/history`, `/trust-scores/appeals` | 점수, 이력, 이의 신청 |
| 템플릿 | `/proposal-templates` | 제안 템플릿 |
| 영향 리뷰 | `/proposals/{id}/impact-review`, `/impact-reviews` | 영향 리뷰와 참여자 |
| 도메인 | `/projects/{project_id}/domains`, `/decision-domains` | 결정 도메인 |

전체 목록은 [엔드포인트 레퍼런스](../api/endpoints)를 참조하세요.

## MCP 도구

| 도구 | 필수 파라미터 | 설명 |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | 제안 목록 조회. 선택 필터 `status`, `proposal_type`, `domain` |
| `proposals.get` | `proposal_id` | 제안 상세 조회 |
| `proposals.create` | `title`, `content`, `project_id` | 초안 상태로 제안 생성 |
| `proposals.create_from_result` | `check_result_id` | 검사 결과로부터 제안 생성 |
| `check_results.create` | `project_id`, `title`, `summary` | 고위험 작업에 대한 검사 결과 기록 |
| `context.get_governance` | `project_id` | 프로젝트의 거버넌스 및 워크플로우 컨텍스트 |

## 다음 단계

- [제안](./proposals) -- 제안 생성 및 관리
- [투표 및 결정](./voting) -- 투표 규칙과 결정
- [신뢰 점수](./trust-scores) -- 신뢰 점수의 작동 방식
