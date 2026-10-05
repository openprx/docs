---
title: REST API 개요
description: "Sylvode는 워크스페이스, 프로젝트, 이슈, 거버넌스, 폼, Flow 등을 위한 REST API를 /api/v1 아래에 제공합니다. 응답 엔벨로프, 오류 코드, 페이지네이션, 헬스 체크를 다룹니다."
---

# REST API 개요

Sylvode는 **Rust**와 **Axum**으로 구축된 REST API를 제공합니다. 모든 라우트는 `/api/v1` 아래에 있으며, 버전이 없는 `/health`와 `/ready`만 예외입니다. 요청과 응답은 JSON이며, 요청은 JWT 액세스 토큰 또는 워크스페이스 봇 토큰으로 인증합니다.

## 기본 URL

```
http://localhost:8081/api/v1
```

`8081`은 번들 compose 스택이 공개하는 API 포트이자 API 자체의 기본 리슨 포트입니다. 프론트엔드의 nginx가 `/api`를 API로 프록시하므로, 프론트엔드를 거치면 같은 API에 `http://localhost:3000/api/v1`로 접근할 수 있습니다. 프로덕션 배포에서는 보통 프론트엔드 URL을 통해 API를 노출합니다.

## 응답 형식

응답은 하나의 JSON 엔벨로프를 사용합니다.

### 성공

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

### 오류

```json
{
  "code": 400,
  "message": "Detailed error description"
}
```

::: warning HTTP 상태
오류는 엔벨로프 안에서 보고됩니다. API 응답의 HTTP 상태는 성공이든 오류든 `200`이므로, HTTP 상태가 아니라 `code`를 확인하세요.
:::

엔벨로프 오류 코드:

| 코드 | 의미 |
|------|---------|
| 400 | 잘못된 요청 (유효성 검사 오류) |
| 401 | 미인증 (토큰이 없거나 유효하지 않음) |
| 403 | 금지됨 (권한 부족) |
| 404 | 찾을 수 없음 |
| 409 | 충돌 (예: 이미 등록된 이메일) |
| 500 | 내부 오류 또는 데이터베이스 오류 |

Flow 및 기타 최신 엔드포인트는 오류 엔벨로프에 안정적인 `error_code` 문자열과, 필요한 경우 `details` 객체를 추가합니다.

## API 카테고리

모든 경로는 `/api/v1` 기준 상대 경로입니다:

| 카테고리 | 경로 | 설명 |
|----------|-------|-------------|
| [인증](./authentication) | `/auth/*` | 등록, 로그인, 토큰 갱신, 로그아웃, 현재 사용자 |
| 관리자 | `/admin/*` | 사용자 관리 및 통계 (시스템 관리자) |
| 워크스페이스 및 멤버 | `/workspaces`, `/workspaces/{id}/members`, `/workspaces/{id}/users` | 워크스페이스, 멤버, 사용자 검색 |
| 봇 토큰 | `/workspaces/{id}/bots`, `/workspaces/{id}/bot-operation-logs` | 봇 토큰 관리 및 작업 기록 |
| 프로젝트 | `/workspaces/{id}/projects`, `/projects/{id}` | 프로젝트 CRUD, 리소스, 컨텍스트, 플러그인 |
| 이슈 | `/projects/{id}/issues`, `/issues/{id}`, `/issues/by-identifier/{identifier}` | 이슈 CRUD, 댓글, 레이블, 활동 |
| 보드 | `/projects/{id}/board` | 칸반 보드 데이터 |
| 워크플로우 | `/workspaces/{id}/workflows`, `/workflows/*`, `/workflow-states/*` | 커스텀 워크플로우 |
| 스프린트 | `/projects/{id}/sprints`, `/sprints/{id}` | 스프린트 CRUD |
| 레이블 | `/workspaces/{id}/labels`, `/labels/{id}` | 레이블 CRUD |
| 검색 | `/search` | 이슈, 프로젝트, 댓글에 대한 부분 문자열 검색 |
| 거버넌스 | `/proposals/*`, `/decisions/*`, `/governance/*`, `/trust-scores/*`, `/vetoers`, `/impact-reviews/*`, `/proposal-templates/*` | 거버넌스 센터 |
| AI | `/projects/{id}/ai-participants/*`, `/projects/{id}/ai/tasks`, `/ai/callbacks/*` | AI 참여자, 작업, 콜백 |
| 폼 | `/forms/*`, `/form-records/*`, `/form-views/*`, `/form-attachments/*` | 유니버설 폼 |
| Flow | `/workspaces/{id}/features/flow`, `/flow/*`, `/collab/*` | Flow 객체 및 협업 |
| 파일 | `/upload`, `/uploads/*` | 파일 업로드 및 다운로드 |
| 웹훅 | `/workspaces/{id}/webhooks/*` | 웹훅 CRUD 및 전달 기록 |
| 알림 | `/notifications/*` | 앱 내 알림 |

핵심 모듈의 엔드포인트는 [엔드포인트 레퍼런스](./endpoints)를 참조하세요.

## 콘텐츠 유형

`POST`, `PUT`, `PATCH` 요청은 `Content-Type: application/json`을 보냅니다. 단, 파일 업로드는 `multipart/form-data`를 사용합니다.

## 페이지네이션

페이지네이션을 지원하는 목록 엔드포인트는 `page`와 `per_page`를 받습니다:

```bash
curl "http://localhost:8081/api/v1/projects/<id>/issues?page=1&per_page=20" \
  -H "Authorization: Bearer <token>"
```

이슈의 경우 `per_page`의 기본값은 15이고 최대 100까지입니다.

## 검색

검색 엔드포인트는 대소문자를 구분하지 않는 부분 문자열 일치로 이슈, 프로젝트, 댓글을 찾습니다:

```bash
curl "http://localhost:8081/api/v1/search?q=authentication" \
  -H "Authorization: Bearer <token>"
```

## 헬스 체크

다음 두 엔드포인트는 인증이 필요 없습니다:

```bash
# Liveness: {"code":0,"message":"success","data":{"status":"ok","service":"api"}}
curl http://localhost:8081/health

# Readiness: pings the database
curl http://localhost:8081/ready
```

## 다음 단계

- [인증](./authentication) -- JWT 인증과 봇 토큰
- [엔드포인트 레퍼런스](./endpoints) -- 엔드포인트 목록
- [MCP 서버](../mcp-server/) -- 140개 도구를 갖춘 AI 친화적 인터페이스
