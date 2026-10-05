---
title: 프로젝트 관리
description: "프로젝트는 워크스페이스 내에서 이슈, 스프린트, 폼, 거버넌스를 구성합니다. Sylvode에서 프로젝트를 생성하고 관리하는 방법을 알아봅니다."
---

# 프로젝트 관리

**프로젝트**는 워크스페이스 안에 있으며 이슈, 스프린트, 폼, 리소스, 거버넌스 제안을 담습니다. 각 프로젝트에는 이슈 식별자의 접두사가 되는 **키**(예: `API`, `FRONT`, `OPS2`)가 있습니다.

## 프로젝트 생성

워크스페이스에서 **프로젝트**를 열고 프로젝트를 생성합니다:

| 필드 | 필수 | 설명 | 예시 |
|-------|----------|-------------|---------|
| 이름 | 예 | 표시 이름 | "Backend API" |
| 키 | 예 | 대문자와 숫자만 허용 | "API" |
| 프로젝트 유형 | 아니요 | `code_project` 같은 시나리오 유형 | `code_project` |
| 설명 | 아니요 | 프로젝트 요약 | "REST API and business logic" |

이슈 식별자는 키와 프로젝트별 일련번호를 조합합니다: `API-1`, `API-2` 등.

프로젝트는 시나리오 템플릿(`scenario_template_key`)으로도 생성할 수 있으며, 이 경우 템플릿의 워크플로우, 폼, 리소스가 설치됩니다. `GET /api/v1/scenario-templates`로 템플릿 목록을 조회합니다.

## 프로젝트 뷰

웹 UI는 프로젝트마다 다음 뷰를 제공합니다:

- **이슈** -- 필터와 검색을 갖춘 목록 뷰.
- **보드** -- 워크플로우 상태마다 열 하나가 있는 칸반 뷰.
- **사이클** -- 스프린트 계획. [스프린트](../issues/sprints)를 참조하세요.
- **폼** -- 유니버설 비즈니스 폼과 그 레코드.

## API 레퍼런스

```bash
# List projects in a workspace
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects

# Create a project
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/projects \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"name": "Backend API", "key": "API"}'

# Get a project
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/projects/<project_id>
```

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/projects` | 프로젝트 생성 (`key`, `name`, 선택적 `description`, `type_key`, `type_settings`, `scenario_template_key`) |
| GET | `/api/v1/workspaces/{workspace_id}/projects` | 프로젝트 목록 조회 |
| GET | `/api/v1/projects/{id}` | 프로젝트 조회 |
| PUT | `/api/v1/projects/{id}` | 프로젝트 수정 |
| DELETE | `/api/v1/projects/{id}` | 프로젝트 삭제 |
| GET | `/api/v1/export/project/{id}` | 프로젝트 내보내기 |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | 프로젝트 가져오기 |

## MCP 도구

| 도구 | 필수 파라미터 | 설명 |
|------|---------------------|-------------|
| `projects.list` | -- | 봇이 속한 워크스페이스의 프로젝트 목록 조회 |
| `projects.get` | `project_id` | 프로젝트 상세 조회 |
| `projects.create` | `key`, `name` | 프로젝트 생성 |
| `projects.update` | `project_id` | 이름, 키, 설명 또는 유형 수정 |
| `projects.delete` | `project_id` | 프로젝트 삭제 |

`sylvode` CLI는 `projects list`, `projects get <ID>`, `projects create --key <KEY> --name <NAME>`을 제공합니다. [CLI](../cli/)를 참조하세요.

## 다음 단계

- [이슈](../issues/) -- 프로젝트에서 이슈 생성 및 관리
- [멤버](./members) -- 워크스페이스 역할
