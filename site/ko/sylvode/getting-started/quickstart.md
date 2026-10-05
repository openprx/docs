---
title: 빠른 시작
description: "Sylvode를 시작하고 첫 관리자를 만든 뒤 첫 번째 워크스페이스, 프로젝트, 이슈를 생성합니다."
---

# 빠른 시작

이 가이드는 Sylvode를 시작하고 첫 번째 워크스페이스, 프로젝트, 이슈를 생성하는 과정을 안내합니다. Docker Compose로 [설치](./installation)를 마쳐 API가 `http://localhost:8081`에, 웹 UI가 `http://localhost:3000`에 공개되어 있다고 가정합니다.

## 1단계: Sylvode 시작

저장소 디렉터리에서 다음을 실행합니다:

```bash
bash scripts/start.sh
```

스크립트는 API, MCP 서버, 프론트엔드가 응답할 때까지 기다린 뒤 서비스 URL과 `docker compose ps` 출력을 표시합니다. 언제든지 서비스 상태를 다시 확인할 수 있습니다:

```bash
docker compose ps
```

## 2단계: 첫 관리자 생성

웹 UI에는 로그인 페이지는 있지만 가입 페이지는 없습니다. 데이터베이스에 사용자가 한 명도 없는 동안에는 `POST /api/v1/auth/register`가 인증 없이 첫 계정을 생성하고 시스템 `admin` 역할을 부여합니다:

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "name": "Admin",
    "password": "a-long-password"
  }'
```

`email`, `name`, `password`는 필수이며, 비밀번호는 8자 이상이어야 합니다.

::: warning 첫 계정만 공개 등록 가능
사용자가 한 명이라도 존재하면 같은 엔드포인트는 시스템 관리자의 bearer 토큰을 요구하며 일반 `user` 계정을 생성합니다. 다른 사람이 API에 접근할 수 있게 되기 전에 첫 계정을 만드세요. 추가 계정은 관리자가 웹 UI의 **관리자 → 사용자**에서 생성합니다.
:::

대신 데이터가 채워진 데모를 원한다면 `scripts/bootstrap-restaurant-demo.sh`가 데모 계정, 워크스페이스, 샘플 레코드가 담긴 `restaurant_ordering_default` 프로젝트, 워크스페이스 봇 토큰을 생성합니다. 이 스크립트는 `OPENPR_DEMO_ALLOW_REMOTE=1`이 설정되지 않으면 로컬이 아닌 API URL을 거부합니다.

## 3단계: 로그인 및 워크스페이스 생성

`http://localhost:3000`을 열고 2단계에서 만든 계정으로 로그인한 뒤 워크스페이스를 생성합니다:

1. **워크스페이스**를 열고 워크스페이스 생성을 선택합니다.
2. 이름을 입력합니다. 슬러그는 이름으로부터 생성되며 편집할 수 있습니다.
3. 확인합니다.

워크스페이스는 프로젝트, 멤버, 레이블, 봇 토큰의 최상위 컨테이너입니다. 워크스페이스를 생성한 사용자가 **owner**가 됩니다.

## 4단계: 프로젝트 생성

워크스페이스 안에서 프로젝트를 생성합니다:

1. 이름과 프로젝트 키(예: `API`)를 입력합니다. 키에는 대문자와 숫자만 사용할 수 있습니다.
2. 프로젝트 유형을 선택합니다.
3. 확인합니다.

이슈 식별자는 프로젝트 키와 프로젝트별 일련번호를 조합합니다(예: `API-1`, `API-2`).

## 5단계: 이슈 생성

프로젝트를 열고 제목과, 선택적으로 설명, 상태, 우선순위, 담당자, 마감일을 입력해 이슈를 생성합니다. 이슈는 REST API로도 생성할 수 있습니다:

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/issues \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{
    "title": "Set up CI pipeline",
    "state": "todo",
    "priority": "high"
  }'
```

`access_token`은 `POST /api/v1/auth/login`이 반환합니다([인증](../api/authentication) 참조). `state`를 생략하면 프로젝트의 기본 상태가 사용되고, `priority`를 생략하면 `medium`이 됩니다.

## 6단계: 칸반 보드 사용

프로젝트의 **보드** 뷰를 엽니다. 이슈는 워크플로우 상태마다 하나의 열로 배치됩니다. 기본 제공 워크플로우의 열은 다음과 같습니다:

| 열 | 상태 |
|--------|-------|
| Backlog | `backlog` |
| Todo | `todo` |
| In Progress | `in_progress` |
| Done | `done` |

프로젝트는 대신 커스텀 워크플로우를 사용할 수 있습니다. [워크플로우 상태](../issues/workflow)를 참조하세요.

## 7단계: 팀 멤버 추가

멤버는 기존 사용자 계정입니다. **워크스페이스 → 멤버**를 열고 사용자를 검색한 뒤 역할을 선택해 추가합니다.

| 역할 | 부여 방식 |
|------|--------------|
| `owner` | 워크스페이스 생성자입니다. owner의 역할은 변경할 수 없습니다. |
| `admin` | 멤버를 추가하거나 편집할 때 선택합니다. admin은 멤버와 워크스페이스 설정을 관리합니다. |
| `member` | 멤버를 추가하거나 편집할 때 선택합니다. |

정확한 규칙은 [멤버 및 권한](../workspace/members)을 참조하세요.

## 8단계: AI 어시스턴트 연결 (선택 사항)

1. MCP stdio 전송용 봇 토큰을 생성합니다. 봇 토큰은 사용하는 전송 방식에 묶이며, 웹 UI에서 만든 토큰은 REST 직접 사용용이므로 이 토큰은 워크스페이스 owner 또는 admin으로서 API로 생성합니다:

   ```bash
   curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <access_token>" \
     -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "mcp_stdio"}'
   ```

   응답에는 원본 `token`이 한 번만 포함되므로 복사해 두세요.
2. 토큰과 워크스페이스 ID를 Sylvode 설정 파일의 `[mcp]` 섹션에 넣습니다:

   ```toml
   [mcp]
   api_url = "http://localhost:8081"
   bot_token = "opr_your_token_here"
   workspace_id = "your-workspace-uuid"
   ```

3. MCP 클라이언트가 이 파일과 함께 `mcp-server` 바이너리를 실행하도록 설정합니다. Claude Desktop의 경우:

   ```json
   {
     "mcpServers": {
       "sylvode": {
         "command": "/path/to/mcp-server",
         "args": ["serve", "--config", "/absolute/path/to/config/sylvode.toml"]
       }
     }
   }
   ```

`mcp-server` 바이너리는 환경 변수를 읽지 않으므로 `env` 블록은 없습니다. 작업 디렉터리는 클라이언트가 정하므로 절대 경로를 사용하세요. 이제 어시스턴트가 프로젝트 목록 조회, 이슈 생성, 스프린트 관리 등 다른 MCP 도구를 호출할 수 있습니다. HTTP 및 SSE 전송 방식은 [MCP 서버](../mcp-server/)를 참조하세요.

## 다음 단계

- [워크스페이스 관리](../workspace/) -- 워크스페이스, 프로젝트, 멤버
- [이슈 및 워크플로우](../issues/) -- 이슈 필드와 상태
- [스프린트 계획](../issues/sprints) -- 스프린트
- [거버넌스 센터](../governance/) -- 제안, 투표, 신뢰 점수
- [API 레퍼런스](../api/) -- REST API
- [MCP 서버](../mcp-server/) -- MCP 전송 방식과 도구
- [CLI](../cli/) -- `sylvode` 명령줄 도구
