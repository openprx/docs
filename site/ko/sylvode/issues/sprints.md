---
title: 스프린트 관리
description: "Sylvode 스프린트로 시간 제한 반복 단위에서 작업을 계획하고 추적합니다. 스프린트를 생성하고, 이슈를 할당하고, 스프린트 상태를 전환합니다."
---

# 스프린트 관리

스프린트는 작업을 구성하고 추적하기 위한 시간 제한 반복입니다. 각 스프린트는 프로젝트에 속하며 이름, 선택적 날짜, 상태를 가집니다. 웹 UI에서는 프로젝트의 **사이클** 뷰에서 스프린트를 관리합니다.

## 스프린트 생성

### API를 통해

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/sprints \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Sprint 1",
    "start_date": "2026-03-24",
    "end_date": "2026-04-07"
  }'
```

### MCP를 통해

```json
{
  "method": "tools/call",
  "params": {
    "name": "sprints.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "name": "Sprint 1",
      "start_date": "2026-03-24",
      "end_date": "2026-04-07"
    }
  }
}
```

## 스프린트 필드

| 필드 | API 이름 | 필수 | 설명 |
|-------|----------|----------|-------------|
| 이름 | `name` | 예 | 스프린트 이름 (예: "Sprint 1") |
| 설명 | `description` | 아니요 | 스프린트 목표 또는 메모 |
| 시작 날짜 | `start_date` | 아니요 | 스프린트 시작 날짜 |
| 종료 날짜 | `end_date` | 아니요 | 스프린트 종료 날짜 |
| 상태 | `status` | 아니요 | `planned`(기본값), `active`, `completed`, `cancelled` |

상태는 스프린트를 생성하거나 수정할 때 명시적으로 설정합니다. 스프린트 상태를 `active`로 바꾸면 웹훅 이벤트 `sprint.started`가 발생하고, `completed`로 바꾸면 `sprint.completed`가 발생합니다.

## 스프린트에 이슈 할당

이슈의 `sprint_id`를 설정합니다:

```bash
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"sprint_id": "<sprint_uuid>"}'
```

MCP 도구 `work_items.create`와 `work_items.update`도 `sprint_id`를 받습니다.

## 스프린트 엔드포인트

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| POST | `/api/v1/projects/{project_id}/sprints` | 스프린트 생성 |
| GET | `/api/v1/projects/{project_id}/sprints` | 프로젝트의 스프린트 목록 조회 |
| PUT | `/api/v1/sprints/{id}` | 스프린트 수정 (상태 포함) |
| DELETE | `/api/v1/sprints/{id}` | 스프린트 삭제 |

## 스프린트 계획 워크플로우

일반적인 사이클:

1. 시작 날짜와 종료 날짜를 지정해 **스프린트를 생성**합니다. 처음 상태는 `planned`입니다.
2. **백로그를 검토**하고 포함할 이슈에 `sprint_id`를 설정합니다.
3. 스프린트 이슈의 **우선순위와 담당자를 설정**합니다.
4. 상태를 `active`로 설정해 **스프린트를 시작**합니다.
5. 보드에서 **진행 상황을 추적**합니다.
6. 상태를 `completed`로 설정해 **스프린트를 완료**합니다.

## MCP 도구

| 도구 | 필수 파라미터 | 설명 |
|------|---------------------|-------------|
| `sprints.list` | `project_id` | 프로젝트의 스프린트 목록 조회 |
| `sprints.create` | `project_id`, `name` | 스프린트 생성. 선택적 `description`, `start_date`, `end_date`, `status` |
| `sprints.update` | `sprint_id` | 이름, 날짜 또는 상태 수정 |
| `sprints.delete` | `sprint_id` | 스프린트 삭제 |

CLI는 `sylvode sprints list --project <PROJECT>`를 제공합니다.

## 다음 단계

- [워크플로우 상태](./workflow) -- 이슈 상태
- [레이블](./labels) -- 이슈 분류
- [이슈 개요](./index) -- 이슈 필드
