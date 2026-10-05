---
title: 제안
description: "Sylvode에서 거버넌스 제안을 생성, 논의, 제출하고 투표합니다. 제안 유형, 사이클 템플릿, 템플릿, 댓글, 연결된 이슈를 다룹니다."
---

# 제안

제안은 Sylvode에서 거버넌스 결정의 진입점입니다. 제안은 팀의 의견이 필요한 변경이나 결정을 설명하며, 초안에서 투표를 거쳐 결정에 이르는 고정된 생명주기를 따릅니다.

## 제안 생명주기

```mermaid
graph LR
    DRAFT["draft"] -->|submit| OPEN["open"]
    OPEN -->|start-voting or discussion window ends| VOTING["voting"]
    VOTING -->|voting window ends| APPROVED["approved"]
    VOTING -->|voting window ends| REJECTED["rejected"]
    OPEN -->|veto| VETOED["vetoed"]
    VOTING -->|veto| VETOED
```

| 상태 | 제안이 이 상태가 되는 경우 |
|--------|---------------------------|
| `draft` | 생성된 직후입니다. 초안만 편집할 수 있습니다. |
| `open` | 작성자가 제출합니다(`POST /proposals/{id}/submit`). 논의 기간이 시작됩니다. |
| `voting` | 작성자가 투표를 시작하거나(`POST /proposals/{id}/start-voting`), 논의 기간이 지나면 워커가 이 상태로 전환합니다. |
| `approved` / `rejected` | 투표 기간이 지나면 워커가 투표를 집계하고 결정을 기록합니다. |
| `vetoed` | 제안이 `open` 또는 `voting` 상태일 때 제안 도메인 중 하나의 거부권자가 거부권을 행사합니다. |
| `archived` | 작성자 또는 관리자가 보관합니다(`POST /proposals/{id}/archive`). |

### 사이클 템플릿 {#cycle-templates}

사이클 템플릿은 논의 기간과 투표 기간을 정합니다:

| `cycle_template` | 논의 | 투표 |
|------------------|-----------:|-------:|
| `rapid` | 1시간 | 1시간 |
| `fast` | 24시간 | 24시간 |
| `standard` | 72시간 | 48시간 |
| `critical` | 168시간 | 72시간 |

지정하지 않으면 기본값은 제안 유형에 따라 달라집니다. `architecture`와 `resource`는 `standard`, `governance`는 `critical`, 나머지는 `rapid`입니다.

## 제안 생성

### 웹 UI를 통해

**제안**을 열고 제목, 유형, 내용, 도메인을 입력해 새 제안을 생성합니다.

### API를 통해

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

| 필드 | 필수 | 값 |
|-------|----------|--------|
| `title` | 예 | -- |
| `proposal_type` | 예 | `feature`, `architecture`, `priority`, `resource`, `governance`, `bugfix` |
| `content` | 예 | 제안 본문 |
| `domains` | 예 | 결정 도메인 최소 1개 |
| `voting_rule` | 아니요 | `simple_majority`(기본값), `absolute_majority`, `consensus` |
| `cycle_template` | 아니요 | `rapid`, `fast`, `standard`, `critical` |
| `template_id` | 아니요 | 필드를 채울 제안 템플릿 |
| `workspace_id` | 아니요 | 템플릿이나 작성자의 단일 워크스페이스에서 추론할 수 없을 때만 필요 |

### MCP를 통해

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

## 제안 템플릿

템플릿은 프로젝트별로 제안 형식을 표준화합니다. 템플릿에는 `name`, 선택 항목인 `description`과 `template_type`, JSON 형식의 `content`, 그리고 `is_default` / `is_active` 플래그가 있습니다. 템플릿은 `/api/v1/proposal-templates`와 **제안 템플릿** 페이지에서 관리합니다. 비활성 템플릿으로는 제안을 생성할 수 없습니다.

## 제안을 이슈에 연결

`issue_id`와 함께 `POST /api/v1/proposals/{id}/issues`를 호출하면 이슈가 제안에 연결됩니다. `GET`은 연결된 이슈 목록을 반환하고, `DELETE /api/v1/proposals/{proposal_id}/issues/{issue_id}`는 연결을 제거합니다. 연결은 `proposal_issue_links`에 저장됩니다.

## 제안 댓글

각 제안에는 이슈 댓글과 별개인 자체 논의 스레드가 있습니다. 댓글에는 `content`와 `comment_type`이 있으며, `comment_type`은 `support`, `concern`, `objection`, `amendment`, `general` 중 하나입니다.

```bash
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"comment_type": "concern", "content": "What about the build time?"}'
```

## MCP 도구

| 도구 | 필수 파라미터 | 설명 |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | 제안 목록 조회. 선택적 `status`, `proposal_type`, `domain` 필터 |
| `proposals.get` | `proposal_id` | 제안 상세 조회 |
| `proposals.create` | `title`, `content`, `project_id` | 초안 상태의 제안 생성 |
| `proposals.create_from_result` | `check_result_id` | 검사 결과로부터 제안 생성 |

## 다음 단계

- [투표 및 결정](./voting) -- 투표 집계 방식과 결정 기록
- [신뢰 점수](./trust-scores) -- 신뢰 점수가 투표 가중치를 정하는 방식
- [거버넌스 개요](./index) -- 모든 거버넌스 모듈
