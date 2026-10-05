---
title: 워크플로우 상태
description: Sylvode 이슈는 워크플로우를 따릅니다. 기본 상태, 커스텀 워크플로우, 유효 워크플로우가 결정되는 방식, 칸반 보드에 대해 알아봅니다.
---

# 워크플로우 상태

Sylvode의 모든 이슈는 워크플로우에서의 위치를 나타내는 **상태**를 가집니다. 칸반 보드는 상태마다 하나의 열을 표시합니다.

Sylvode는 4개 상태로 이루어진 내장 시스템 워크플로우를 기본으로 제공하며, 커스텀 워크플로우도 지원합니다. 프로젝트에 적용되는 워크플로우, 즉 **유효 워크플로우**는 프로젝트, 워크스페이스, 시스템 기본값 순으로 결정됩니다.

## 기본 상태

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> DN["Done"]
```

| 상태 | 키 | 카테고리 | 초기 상태 | 종료 상태 |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `active` | 예 | 아니요 |
| Todo | `todo` | `active` | 아니요 | 아니요 |
| In Progress | `in_progress` | `active` | 아니요 | 아니요 |
| Done | `done` | `done` | 아니요 | 예 |

시스템 기본 워크플로우는 수정할 수 없습니다. 상태를 바꾸려면 커스텀 워크플로우를 만드세요. 이 워크플로우의 `done` 카테고리는 이를 생성하는 마이그레이션이 설정하며, 직접 만드는 상태는 [커스텀 워크플로우](#custom-workflows)에 나열된 카테고리 중에서 고릅니다.

## 상태 변경

API는 새 상태가 프로젝트의 유효 워크플로우에 속하는지만 확인하며, 어떤 상태 다음에 어떤 상태가 올 수 있는지는 제한하지 않습니다. 어떤 상태에서든 다른 어떤 상태로든 설정할 수 있습니다.

유효 워크플로우에 속하지 않는 상태를 보내면 요청이 거부되며, `code`가 `400`이고 메시지에 허용되는 상태 목록(`state must be one of: ...`)이 담긴 오류 엔벨로프가 반환됩니다.

## 커스텀 워크플로우 {#custom-workflows}

프로젝트의 유효 워크플로우는 다음 순서로 결정됩니다:

```
Project workflow  >  Workspace workflow  >  System default
```

워크플로우는 워크스페이스 단위로 생성되어 프로젝트에 할당됩니다. REST API에는 워크스페이스 전체에 워크플로우를 할당하는 엔드포인트가 없습니다. 커스텀 워크플로우는 `workflows` 및 `workflow_states` 테이블에 저장됩니다(마이그레이션 `0024_workflow_config.sql`).

각 상태에는 다음 속성이 있습니다:

| 필드 | 타입 | 설명 |
|-------|------|-------------|
| `key` | string | 기계가 읽을 수 있는 식별자(예: `in_review`), 워크플로우 내에서 고유 |
| `display_name` | string | 사람이 읽을 수 있는 이름(예: "In Review") |
| `category` | string | `unstarted`, `active`, `completed` 또는 `cancelled`(기본값 `active`) |
| `position` | integer | 표시 순서, 워크플로우 내에서 고유 |
| `color` | string | 상태 배지 색상 |
| `is_initial` | boolean | 새 이슈의 기본 상태인지 여부 |
| `is_terminal` | boolean | 이 상태가 완료를 나타내는지 여부 |

### API로 커스텀 워크플로우 만들기

**1단계 -- 워크스페이스에 워크플로우 생성:**

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/workflows \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Engineering Flow",
    "description": "Adds review and QA states"
  }'
```

**2단계 -- 워크플로우에 상태 추가:**

```bash
curl -X POST http://localhost:8081/api/v1/workflows/<workflow_id>/states \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "key": "in_review",
    "display_name": "In Review",
    "category": "active",
    "position": 4,
    "color": "#f59e0b",
    "is_initial": false,
    "is_terminal": false
  }'
```

**3단계 -- 프로젝트에 워크플로우 할당:**

```bash
curl -X PUT http://localhost:8081/api/v1/projects/<project_id>/workflow \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"workflow_id": "<workflow_id>"}'
```

`"workflow_id": null`을 보내면 프로젝트 자체 워크플로우가 제거되어 다시 워크스페이스 또는 시스템 워크플로우가 적용됩니다.

### 워크플로우 엔드포인트

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/workflows` | 워크플로우 생성(`name`, 선택 사항 `description`) |
| GET | `/api/v1/workspaces/{workspace_id}/workflows` | 워크플로우 목록 조회 |
| GET / PUT / DELETE | `/api/v1/workflows/{workflow_id}` | 워크플로우 조회, 수정 또는 삭제 |
| GET / POST | `/api/v1/workflows/{workflow_id}/states` | 상태 목록 조회 또는 추가 |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | 상태 순서 변경(`state_ids`) |
| PUT / DELETE | `/api/v1/workflow-states/{state_id}` | 상태 수정 또는 삭제 |
| PUT | `/api/v1/projects/{project_id}/workflow` | 프로젝트에 워크플로우 할당(`workflow_id`) |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | 프로젝트의 유효 워크플로우 조회 |

웹 UI에서는 **Workspace → Workflows**에서 워크플로우를 관리합니다.

### 예시: 6단계 엔지니어링 워크플로우

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> IR["In Review"]
    IR --> QA["QA"]
    QA --> DN["Done"]
```

| 상태 | 키 | 카테고리 | 초기 상태 | 종료 상태 |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `unstarted` | 예 | 아니요 |
| Todo | `todo` | `unstarted` | 아니요 | 아니요 |
| In Progress | `in_progress` | `active` | 아니요 | 아니요 |
| In Review | `in_review` | `active` | 아니요 | 아니요 |
| QA | `qa` | `active` | 아니요 | 아니요 |
| Done | `done` | `completed` | 아니요 | 예 |

## 칸반 보드

프로젝트의 **Board** 뷰는 유효 워크플로우의 상태마다 하나의 열을 상태 순서대로 두고 이슈를 카드로 표시합니다. `GET /api/v1/projects/{project_id}/board`가 보드 데이터를 반환합니다.

## API로 상태 업데이트

```bash
# Move an issue to "in_progress"
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"state": "in_progress"}'
```

## MCP로 상태 업데이트

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.update",
    "arguments": {
      "work_item_id": "<issue_uuid>",
      "state": "in_progress"
    }
  }
}
```

## 우선순위 수준

| 우선순위 | 값 |
|----------|-------|
| 낮음 | `low` |
| 보통 | `medium`(기본값) |
| 높음 | `high` |
| 긴급 | `urgent` |

## 다음 단계

- [스프린트 계획](./sprints) -- 이슈를 스프린트로 구성
- [레이블](./labels) -- 이슈 분류
- [이슈 개요](./index) -- 이슈 필드
