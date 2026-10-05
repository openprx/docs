---
title: API 엔드포인트 레퍼런스
description: /api/v1 아래의 핵심 Sylvode REST API 엔드포인트 레퍼런스 -- 인증, 워크스페이스, 멤버, 봇 토큰, 프로젝트, 이슈, 댓글, 레이블, 스프린트, 워크플로우, 거버넌스, AI, 업로드, 웹훅, 검색, 관리.
---

# API 엔드포인트 레퍼런스

이 페이지는 핵심 모듈의 엔드포인트를 나열합니다. 별도로 명시하지 않는 한 모든 경로는 `/api/v1` 아래에 있으며, 표시된 경우를 제외하고 모두 인증이 필요합니다. 폼(Forms), Flow, 플러그인, 프로젝트 타입, 시나리오 템플릿에는 여기에 나열되지 않은 추가 엔드포인트가 있습니다. 모든 라우트는 `apps/api/src/main.rs`에서 등록됩니다.

경로 매개변수는 `{name}` 형식으로 표기합니다.

## 인증

| 메서드 | 엔드포인트 | 설명 | 인증 |
|--------|----------|-------------|------|
| POST | `/api/v1/auth/register` | 계정 생성. 사용자가 한 명도 없을 때만 공개됨 | 첫 계정 이후에는 관리자 토큰 |
| POST | `/api/v1/auth/login` | 로그인 및 토큰 받기 | 없음 |
| POST | `/api/v1/auth/refresh` | 토큰 쌍 갱신 | 없음 (리프레시 토큰) |
| POST | `/api/v1/auth/logout` | 로그아웃 | -- |
| GET | `/api/v1/auth/me` | 현재 사용자 | 예 |
| PUT | `/api/v1/auth/me/profile` | 프로필 업데이트 | 예 |
| PUT | `/api/v1/auth/me/password` | 비밀번호 변경 | 예 |
| GET, PUT | `/api/v1/auth/me/preferences` | 알림 환경설정 | 예 |

## 워크스페이스

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces` | 사용자의 워크스페이스 나열 |
| POST | `/api/v1/workspaces` | 워크스페이스 생성 (`slug`, `name`) |
| GET | `/api/v1/workspaces/{id}` | 워크스페이스 조회 |
| PUT | `/api/v1/workspaces/{id}` | 워크스페이스 업데이트 |
| DELETE | `/api/v1/workspaces/{id}` | 워크스페이스 삭제 |
| GET | `/api/v1/workspaces/{workspace_id}/activities` | 워크스페이스 활동 피드 |

## 워크스페이스 멤버

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | 멤버 나열 |
| POST | `/api/v1/workspaces/{workspace_id}/members` | 멤버 추가 (`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | 멤버 역할 변경 |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | 멤버 제거 |
| GET | `/api/v1/workspaces/{workspace_id}/users` | 추가할 사용자 검색 |

## 봇 토큰

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/bots` | 봇 토큰 나열 |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | 봇 토큰 생성 |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | 봇 토큰 폐기 |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | 봇 작업 기록 |

## 프로젝트

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/projects` | 프로젝트 나열 |
| POST | `/api/v1/workspaces/{workspace_id}/projects` | 프로젝트 생성 |
| GET | `/api/v1/projects/{id}` | 프로젝트 조회 |
| PUT | `/api/v1/projects/{id}` | 프로젝트 업데이트 |
| DELETE | `/api/v1/projects/{id}` | 프로젝트 삭제 |
| GET | `/api/v1/projects/{project_id}/activities` | 프로젝트 활동 피드 |
| GET | `/api/v1/projects/{project_id}/board` | 칸반 보드 데이터 |
| GET | `/api/v1/export/project/{id}` | 프로젝트 내보내기 |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | 프로젝트 가져오기 |

## 이슈 (작업 항목)

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/issues` | 이슈 나열 (`page`, `per_page`, `state`, `assignee_id`, `priority`, `label_ids`, `sort_by`, `sort_order`) |
| POST | `/api/v1/projects/{project_id}/issues` | 이슈 생성 |
| GET | `/api/v1/issues/{id}` | UUID로 이슈 조회 |
| GET | `/api/v1/issues/by-identifier/{identifier}` | 식별자(예: `API-42`)로 이슈 조회 |
| PUT | `/api/v1/issues/{id}` | 이슈 업데이트 |
| DELETE | `/api/v1/issues/{id}` | 이슈 삭제 |
| GET | `/api/v1/issues/{issue_id}/activities` | 이슈 활동 피드 |
| GET | `/api/v1/my/issues` | 현재 사용자의 이슈 |

### 이슈 필드 (생성/업데이트)

```json
{
  "title": "string (required on create)",
  "description": "string",
  "state": "a state key of the project's effective workflow",
  "priority": "low | medium | high | urgent",
  "assignee_id": "uuid",
  "sprint_id": "uuid",
  "due_at": "date-time"
}
```

## 댓글

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/issues/{issue_id}/comments` | 이슈의 댓글 나열 |
| POST | `/api/v1/issues/{issue_id}/comments` | 댓글 생성 (`content`, 선택적 `mentions`) |
| PUT | `/api/v1/comments/{id}` | 댓글 업데이트 |
| DELETE | `/api/v1/comments/{id}` | 댓글 삭제 |

## 레이블

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/labels` | 워크스페이스 레이블 나열 |
| POST | `/api/v1/workspaces/{workspace_id}/labels` | 레이블 생성 |
| GET | `/api/v1/projects/{project_id}/labels` | 프로젝트에서 사용할 수 있는 레이블 |
| PUT | `/api/v1/labels/{id}` | 레이블 업데이트 |
| DELETE | `/api/v1/labels/{id}` | 레이블 삭제 |
| GET | `/api/v1/issues/{issue_id}/labels` | 이슈의 레이블 나열 |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | 이슈에 레이블 추가 |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | 여러 레이블 추가 (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | 이슈에서 레이블 제거 |

## 스프린트

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/sprints` | 스프린트 나열 |
| POST | `/api/v1/projects/{project_id}/sprints` | 스프린트 생성 |
| PUT | `/api/v1/sprints/{id}` | 스프린트 업데이트 |
| DELETE | `/api/v1/sprints/{id}` | 스프린트 삭제 |

## 워크플로우

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET, POST | `/api/v1/workspaces/{workspace_id}/workflows` | 워크플로우 나열 또는 생성 |
| GET, PUT, DELETE | `/api/v1/workflows/{workflow_id}` | 워크플로우 조회, 업데이트 또는 삭제 |
| GET, POST | `/api/v1/workflows/{workflow_id}/states` | 상태 나열 또는 추가 |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | 상태 순서 변경 |
| PUT, DELETE | `/api/v1/workflow-states/{state_id}` | 상태 업데이트 또는 삭제 |
| PUT | `/api/v1/projects/{project_id}/workflow` | 프로젝트에 워크플로우 할당 |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | 프로젝트의 유효 워크플로우 |

## 제안

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/proposals` | 제안 나열 (`status`, `proposal_type`, `domain`, `page`, `per_page`, `sort`) |
| POST | `/api/v1/proposals` | 제안 생성 |
| GET, PATCH, DELETE | `/api/v1/proposals/{id}` | 제안 조회, 업데이트 또는 삭제 (업데이트와 삭제는 `draft` 상태에서만 가능) |
| POST | `/api/v1/proposals/{id}/submit` | 초안 제출 (작성자) |
| POST | `/api/v1/proposals/{id}/start-voting` | 투표 시작 (작성자) |
| POST | `/api/v1/proposals/{id}/archive` | 보관 (작성자 또는 관리자) |
| GET, POST | `/api/v1/proposals/{id}/votes` | 투표 나열 또는 투표 행사 (`choice`, `reason`) |
| DELETE | `/api/v1/proposals/{id}/votes/mine` | 내 투표 철회 |
| GET, POST | `/api/v1/proposals/{id}/comments` | 제안 댓글 나열 또는 추가 |
| GET, POST | `/api/v1/proposals/{id}/issues` | 이슈 나열 또는 연결 |
| DELETE | `/api/v1/proposals/{proposal_id}/issues/{issue_id}` | 이슈 연결 해제 |
| GET | `/api/v1/proposals/{id}/decision` | 제안의 결정 |
| GET | `/api/v1/proposals/{id}/timeline`, `/api/v1/proposals/{id}/chain` | 타임라인과 체인 |

## 거부권

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET, POST, DELETE | `/api/v1/proposals/{id}/veto` | 거부권 조회, 행사 또는 철회 |
| POST | `/api/v1/proposals/{id}/veto/escalation` | 거부권 에스컬레이션 (제안 작성자) |
| POST | `/api/v1/proposals/{id}/veto/escalation/vote` | 에스컬레이션 투표 (`overturn`) |
| GET, POST, DELETE | `/api/v1/vetoers` | 거부권자 나열, 부여 또는 회수 |

## 거버넌스와 결정

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET, PUT | `/api/v1/governance/config` | 프로젝트별 거버넌스 설정 (`project_id`) |
| GET | `/api/v1/governance/audit-logs` | 거버넌스 감사 로그 |
| GET | `/api/v1/decisions` | 결정 나열 |
| GET | `/api/v1/decisions/{id}` | 결정 조회 |
| GET | `/api/v1/decisions/analytics` | 결정 분석 |
| GET, POST, PATCH, DELETE | `/api/v1/proposals/{id}/impact-review` | 제안의 영향 검토 |
| GET | `/api/v1/impact-reviews` | 영향 검토 나열 |
| GET, POST, PUT, DELETE | `/api/v1/proposal-templates`, `/api/v1/proposal-templates/{id}` | 제안 템플릿 |

## 신뢰 점수

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/trust-scores` | 신뢰 점수 나열 |
| GET | `/api/v1/trust-scores/{user_id}` | 사용자의 신뢰 점수 |
| GET | `/api/v1/trust-scores/{user_id}/history` | 사용자의 점수 이력 |
| GET | `/api/v1/trust-scores/{user_id}/{domain}` | 한 도메인에서의 사용자 점수 |
| GET, POST | `/api/v1/trust-scores/appeals` | 이의 신청 나열 또는 제출 (`log_id`, `reason`) |
| GET, PATCH, DELETE | `/api/v1/trust-scores/appeals/{id}` | 이의 신청 조회, 검토 또는 삭제 |

## AI 참여자와 작업

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET, POST | `/api/v1/projects/{project_id}/ai-participants` | AI 참여자 나열 또는 등록 |
| GET, PATCH, DELETE | `/api/v1/projects/{project_id}/ai-participants/{id}` | AI 참여자 조회, 업데이트 또는 제거 |
| GET | `/api/v1/projects/{project_id}/ai-participants/{id}/stats` | AI 참여자 통계 |
| GET, POST | `/api/v1/projects/{project_id}/ai/tasks` | AI 작업 나열 또는 생성 |
| POST | `/api/v1/ai/callbacks/task/{task_id}/progress` | 작업 진행 상황 보고 |
| POST | `/api/v1/ai/callbacks/task/{task_id}/complete` | 작업 완료 처리 |
| POST | `/api/v1/ai/callbacks/task/{task_id}/fail` | 작업 실패 처리 |

## 파일 업로드

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| POST | `/api/v1/upload` | 파일 업로드 (`multipart/form-data`, 필드 `file`, 최대 50 MB) |
| GET | `/api/v1/uploads/{file_name}` | 업로드된 파일 다운로드 |

허용되는 확장자: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`.

## 웹훅

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/webhooks` | 웹훅 나열 |
| POST | `/api/v1/workspaces/{workspace_id}/webhooks` | 웹훅 생성 (`url`, `events`, 선택적으로 `name`, `secret`, `active`, `bot_user_id`) |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | 웹훅 조회 |
| PATCH | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | 웹훅 업데이트 |
| DELETE | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | 웹훅 삭제 |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` | 전달 기록 |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries/{delivery_id}` | 단일 전달 기록 |

`events`는 정확히 다음 14개 이름만 허용합니다: `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`. [워크스페이스 웹훅](../workspace/#webhooks)을 참조하세요.

## 알림

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/notifications` | 알림 나열 |
| GET | `/api/v1/notifications/unread-count` | 읽지 않은 알림 수 |
| PATCH 또는 PUT | `/api/v1/notifications/{id}/read` | 하나를 읽음으로 표시 |
| PATCH 또는 PUT | `/api/v1/notifications/read-all` | 모두 읽음으로 표시 |
| DELETE | `/api/v1/notifications/{id}` | 알림 삭제 |

## 검색

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET | `/api/v1/search?q=<query>` | 이슈, 프로젝트, 댓글에 대한 부분 문자열 검색 (`type`, `limit`) |

## 관리

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| GET, POST | `/api/v1/admin/users` | 사용자 나열 또는 생성 (시스템 관리자) |
| GET, PUT, DELETE | `/api/v1/admin/users/{id}` | 사용자 조회, 업데이트 또는 삭제 (시스템 관리자) |
| PATCH | `/api/v1/admin/users/{id}/status` | 사용자 활성화 또는 비활성화 |
| PUT | `/api/v1/admin/users/{id}/password` | 사용자 비밀번호 재설정 |
| GET | `/api/v1/admin/stats` | 시스템 통계 |

## 상태 확인

이 두 경로는 `/api/v1` 바깥에 있습니다.

| 메서드 | 엔드포인트 | 설명 | 인증 |
|--------|----------|-------------|------|
| GET | `/health` | 활성 상태(Liveness) | 없음 |
| GET | `/ready` | 준비 상태(Readiness), 데이터베이스 핑 포함 | 없음 |

## 다음 단계

- [인증](./authentication) -- 토큰
- [API 개요](./index) -- 응답 형식 및 규칙
- [MCP 서버](../mcp-server/) -- AI 친화적 인터페이스
