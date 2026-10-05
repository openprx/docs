---
title: 워크스페이스 관리
description: "워크스페이스는 Sylvode의 최상위 조직 단위입니다. 워크스페이스를 생성, 설정, 관리하는 방법을 알아봅니다."
---

# 워크스페이스 관리

**워크스페이스**는 Sylvode의 최상위 조직 단위입니다. 각 워크스페이스는 자체 프로젝트, 멤버, 레이블, 봇 토큰, 웹훅, 워크플로우를 가지며, 사용자는 여러 워크스페이스에 속할 수 있습니다.

## 워크스페이스 생성

로그인한 뒤 **워크스페이스**를 열고 다음 항목으로 워크스페이스를 생성합니다:

| 필드 | 필수 | 설명 |
|-------|----------|-------------|
| 이름 | 예 | 표시 이름 (예: "Engineering Team") |
| 슬러그 | 예 | URL 친화적 식별자. 웹 UI가 이름으로부터 생성합니다 |

워크스페이스를 생성한 사용자가 워크스페이스 **owner**가 됩니다.

## 워크스페이스 구조

```mermaid
graph TB
    WS["Workspace"]
    WS --> P1["Project A<br/>(key: PROJ)"]
    WS --> P2["Project B<br/>(key: API)"]
    WS --> M["Members<br/>owner · admin · member"]
    WS --> BOT["Bot tokens<br/>(opr_ prefix)"]
    WS --> WH["Webhooks"]
    WS --> WF["Workflows"]
    WS --> LB["Labels"]

    P1 --> I1["Issues"]
    P1 --> S1["Sprints"]
    P2 --> I2["Issues"]
    P2 --> S2["Sprints"]
```

레이블은 워크스페이스별로 생성됩니다. [레이블](../issues/labels)을 참조하세요.

## 워크스페이스 페이지

웹 UI는 워크스페이스 관리를 다음 페이지로 나눕니다:

- **프로젝트** -- 워크스페이스의 프로젝트. [프로젝트](./projects)를 참조하세요.
- **멤버** -- 기존 사용자 추가, 역할 변경, 멤버 제거, 봇 토큰 관리. [멤버](./members)를 참조하세요.
- **웹훅** -- 외부 연동을 위한 아웃바운드 웹훅 엔드포인트.
- **워크플로우** -- 커스텀 워크플로우 상태. [워크플로우 상태](../issues/workflow)를 참조하세요.
- **연결** -- 워크스페이스 봇의 메타데이터 전용 작업 기록.
- **Flow** -- 워크스페이스의 Flow 페이지, 내비게이터, Collection.
- **설정** -- 워크스페이스 이름 변경(슬러그는 읽기 전용으로 표시됨) 또는 삭제.

## API 접근

```bash
# List workspaces
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces

# Get workspace details
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>
```

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| POST | `/api/v1/workspaces` | 워크스페이스 생성 (`slug`, `name`) |
| GET | `/api/v1/workspaces` | 워크스페이스 목록 조회 |
| GET | `/api/v1/workspaces/{id}` | 워크스페이스 조회 |
| PUT | `/api/v1/workspaces/{id}` | `name` 또는 `slug` 수정 |
| DELETE | `/api/v1/workspaces/{id}` | 워크스페이스 삭제 |

## 웹훅 {#webhooks}

워크스페이스 웹훅은 이벤트를 HTTP 엔드포인트로 전달하며, `X-Webhook-Signature: sha256=<hex>`에 HMAC-SHA256 서명을 담습니다. 웹훅은 `/api/v1/workspaces/{workspace_id}/webhooks` 아래에서 관리합니다.

웹훅은 정확히 다음 14개 이벤트만 구독할 수 있으며, 웹훅을 생성하거나 수정할 때 그 외의 이벤트 이름은 API가 거부합니다:

| 영역 | 이벤트 |
|------|--------|
| 이슈 | `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed` |
| 댓글 | `comment.created`, `comment.updated`, `comment.deleted` |
| 레이블 | `label.added`, `label.removed` |
| 스프린트 | `sprint.started`, `sprint.completed` |
| AI 작업 | `ai.task_completed`, `ai.task_failed` |

웹 UI의 **웹훅** 페이지에서는 `issue.created`, `issue.updated`, `comment.created`를 선택할 수 있으며, 나머지 이벤트를 구독하려면 API를 사용하세요. 각 전달은 한 번만 전송되며 요청 헤더, 응답 상태, 응답 본문과 함께 기록됩니다. 자동 재시도는 없습니다. 전달 기록은 `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` 아래에서 조회합니다.

모든 전달에는 `Content-Type: application/json`, `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`, `X-Webhook-Signature`, `X-Webhook-Event`, `X-Webhook-Delivery` 헤더가 포함됩니다. 사설 주소나 내부 주소로 해석되는 엔드포인트는 [`[outbound]`](../configuration/#outbound-requests)에 등록되어 있지 않으면 거부됩니다. [Sylvode Webhook](/ko/sylvode-webhook/)은 이러한 전달을 받아 에이전트로 분배하는 수신기입니다.

## MCP 접근

MCP 서버와 `sylvode` CLI는 설정 파일의 `mcp.workspace_id`로 지정된 워크스페이스 안에서 동작하며, 봇 토큰은 자신이 속한 워크스페이스에서만 작동합니다. `projects.list` 같은 MCP 도구는 해당 워크스페이스를 대상으로 동작하며, 호출마다 워크스페이스를 선택할 수는 없습니다.

## 다음 단계

- [프로젝트](./projects) -- 워크스페이스에서 프로젝트 생성 및 관리
- [멤버 및 권한](./members) -- 멤버, 역할, 봇 토큰
