---
title: 이슈 및 추적
description: Sylvode 이슈(작업 항목)는 핵심 작업 단위입니다. 상태, 우선순위, 담당자, 스프린트, 레이블, 댓글로 작업, 버그, 기능을 추적합니다.
---

# 이슈 및 추적

이슈(작업 항목이라고도 함)는 Sylvode의 핵심 작업 단위입니다. 프로젝트 내의 작업, 버그, 기능 또는 추적 가능한 모든 작업을 나타냅니다.

## 이슈 필드

| 필드 | API 이름 | 필수 | 설명 |
|-------|----------|----------|-------------|
| 제목 | `title` | 예 | 작업에 대한 간단한 설명 |
| 설명 | `description` | 아니요 | 상세 설명 |
| 상태 | `state` | 아니요 | 프로젝트 유효 워크플로우의 상태([워크플로우](./workflow) 참조). 기본값은 프로젝트의 기본 상태 |
| 우선순위 | `priority` | 아니요 | `low`, `medium`, `high` 또는 `urgent`. 기본값은 `medium` |
| 담당자 | `assignee_id` | 아니요 | 이슈를 담당하는 사용자(사람 또는 봇) |
| 스프린트 | `sprint_id` | 아니요 | 이슈가 속한 스프린트 |
| 마감일 | `due_at` | 아니요 | 목표 완료 날짜 |
| 레이블 | -- | 아니요 | 레이블 엔드포인트로 추가([레이블](./labels) 참조) |

## 이슈 식별자

각 이슈는 프로젝트 키와 프로젝트별 순차 번호로 구성된, 사람이 읽을 수 있는 식별자를 가집니다:

```
API-1, API-2, API-3, ...
FRONT-1, FRONT-2, ...
```

`GET /api/v1/issues/by-identifier/{identifier}`와 MCP 도구 `work_items.get_by_identifier`로 식별자를 통해 이슈를 조회할 수 있습니다.

## 이슈 생성

### 웹 UI를 통해

1. 프로젝트의 **Issues** 뷰를 엽니다.
2. 이슈를 만들고 제목과 선택 필드를 입력합니다.
3. 저장합니다.

### REST API를 통해

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Implement user settings page",
    "description": "Add a settings page where users can update their profile.",
    "state": "todo",
    "priority": "medium",
    "assignee_id": "<user_uuid>"
  }'
```

### MCP를 통해

```json
{
  "method": "tools/call",
  "params": {
    "name": "work_items.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Implement user settings page",
      "state": "todo",
      "priority": "medium"
    }
  }
}
```

### CLI를 통해

```bash
sylvode work-items create --project <project_uuid> --title "Implement user settings page" --state todo
```

## 댓글

```bash
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"content": "Fixed in commit abc123. Ready for review."}'
```

댓글에는 `mentions`(사용자 UUID)를 담을 수 있습니다. 댓글은 MCP 도구 `comments.create`, `comments.list`, `comments.delete`와 `sylvode comments list|create`로도 사용할 수 있습니다.

## 활동 피드

변경 사항은 활동 피드에 기록되며, 이슈별, 프로젝트별, 워크스페이스별로 조회할 수 있습니다:

| 엔드포인트 | 범위 |
|----------|-------|
| `GET /api/v1/issues/{issue_id}/activities` | 하나의 이슈 |
| `GET /api/v1/projects/{project_id}/activities` | 하나의 프로젝트 |
| `GET /api/v1/workspaces/{workspace_id}/activities` | 하나의 워크스페이스 |

## 파일 업로드

`POST /api/v1/upload`는 `file` 필드가 있는 `multipart/form-data`를 최대 50 MB까지 받습니다:

```bash
curl -X POST http://localhost:8081/api/v1/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@screenshot.png"
```

또는 내용을 base64로 인코딩하여 MCP로 업로드할 수 있습니다:

```json
{
  "method": "tools/call",
  "params": {
    "name": "files.upload",
    "arguments": {
      "filename": "screenshot.png",
      "content_base64": "<base64_encoded_content>"
    }
  }
}
```

허용되는 확장자: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`. MCP 도구 `work_items.create`, `work_items.update`, `comments.create`는 `attachments` 인수를 받습니다.

## 검색

`GET /api/v1/search`는 대소문자를 구분하지 않는 부분 문자열 일치로 이슈(제목과 설명), 프로젝트(이름, 키, 설명), 댓글을 검색합니다:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/search?q=authentication&type=issue&limit=20"
```

`type`은 `issue`, `project` 또는 `comment`이며(생략하면 세 가지 모두), `limit`의 기본값은 50, 최댓값은 100입니다. MCP 도구 `search.all`과 `sylvode search <QUERY>`도 같은 검색을 사용합니다. `work_items.search`는 호출자가 접근할 수 있는 프로젝트 전체에서 작업 항목을 검색합니다.

## MCP 도구

| 도구 | 필수 파라미터 | 설명 |
|------|---------------------|-------------|
| `work_items.list` | `project_id` | 필터와 페이지네이션으로 프로젝트의 이슈 목록 조회 |
| `work_items.get` | `work_item_id` | UUID로 이슈 조회 |
| `work_items.get_by_identifier` | `identifier` | 식별자로 이슈 조회(예: `API-42`) |
| `work_items.create` | `project_id`, `title` | 이슈 생성 |
| `work_items.update` | `work_item_id` | 이슈 수정 |
| `work_items.delete` | `work_item_id` | 이슈 삭제 |
| `work_items.search` | `query` | 이슈 검색 |
| `comments.create` | `work_item_id`, `content` | 댓글 추가 |
| `comments.list` | `work_item_id` | 댓글 목록 조회 |
| `comments.delete` | `comment_id` | 댓글 삭제 |
| `files.upload` | `filename`, `content_base64` | 파일 업로드 |

## 다음 단계

- [워크플로우 상태](./workflow) -- 이슈 수명 주기
- [스프린트 계획](./sprints) -- 이슈를 스프린트로 구성
- [레이블](./labels) -- 이슈 분류
