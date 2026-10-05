---
title: 레이블
description: "Sylvode에서 색상 코드가 있는 레이블로 이슈를 구성하고 분류합니다. 레이블은 워크스페이스에 속하며 워크스페이스 내 모든 프로젝트의 이슈에 사용할 수 있습니다."
---

# 레이블

레이블은 이슈를 분류하고 필터링합니다. 각 레이블에는 이름, 색상, 선택적 설명이 있습니다. 레이블은 **워크스페이스**에 속합니다. 워크스페이스의 모든 프로젝트가 레이블을 사용할 수 있으며, 프로젝트의 레이블 목록을 조회하면 해당 워크스페이스의 레이블이 반환됩니다.

## 레이블 생성

### API를 통해

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/labels \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "bug",
    "color": "#ef4444",
    "description": "Something is not working"
  }'
```

`name`은 필수이고 `color`와 `description`은 선택 사항입니다.

### MCP를 통해

```json
{
  "method": "tools/call",
  "params": {
    "name": "labels.create",
    "arguments": {
      "name": "bug",
      "color": "#ef4444"
    }
  }
}
```

## 레이블 구성 예시

다음은 제안일 뿐이며, Sylvode가 레이블을 자동으로 만들어 주지는 않습니다.

### 유형별

| 레이블 | 색상 | 설명 |
|-------|-------|-------------|
| `bug` | `#ef4444` (빨간색) | 무언가가 고장남 |
| `feature` | `#3b82f6` (파란색) | 새 기능 요청 |
| `enhancement` | `#8b5cf6` (보라색) | 기존 기능 개선 |
| `documentation` | `#06b6d4` (청록색) | 문서 업데이트 |
| `refactor` | `#f59e0b` (호박색) | 코드 리팩토링 |

### 우선순위별

| 레이블 | 색상 | 설명 |
|-------|-------|-------------|
| `P0-critical` | `#dc2626` (빨간색) | 프로덕션 중단 |
| `P1-high` | `#ea580c` (주황색) | 주요 기능 고장 |
| `P2-medium` | `#eab308` (노란색) | 치명적이지 않은 문제 |
| `P3-low` | `#22c55e` (초록색) | 있으면 좋음 |

## 이슈에 레이블 추가

### API를 통해

```bash
# Add one label to an issue
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/<label_id> \
  -H "Authorization: Bearer <token>"

# Add several labels at once
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/batch \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"label_ids": ["<label_uuid>", "<label_uuid>"]}'
```

### MCP를 통해

| 도구 | 필수 파라미터 | 설명 |
|------|---------------------|-------------|
| `work_items.add_label` | `work_item_id`, `label_id` | 레이블 하나 추가 |
| `work_items.add_labels` | `work_item_id`, `label_ids` | 여러 레이블 추가 |
| `work_items.remove_label` | `work_item_id`, `label_id` | 레이블 제거 |
| `work_items.list_labels` | `work_item_id` | 이슈의 레이블 목록 조회 |

## 레이블 엔드포인트

| 메서드 | 엔드포인트 | 설명 |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/labels` | 레이블 생성 |
| GET | `/api/v1/workspaces/{workspace_id}/labels` | 워크스페이스 레이블 목록 조회 |
| GET | `/api/v1/projects/{project_id}/labels` | 프로젝트에서 사용할 수 있는 레이블 목록 조회 |
| PUT | `/api/v1/labels/{id}` | 레이블 수정 |
| DELETE | `/api/v1/labels/{id}` | 레이블 삭제 |
| GET | `/api/v1/issues/{issue_id}/labels` | 이슈의 레이블 목록 조회 |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | 이슈에 레이블 추가 |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | 여러 레이블 추가 (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | 이슈에서 레이블 제거 |

## 레이블 관리 MCP 도구

| 도구 | 필수 파라미터 | 설명 |
|------|---------------------|-------------|
| `labels.list` | -- | 워크스페이스 레이블 목록 조회 |
| `labels.list_by_project` | `project_id` | 프로젝트에서 사용할 수 있는 레이블 목록 조회 |
| `labels.create` | `name` | 레이블 생성. `color`는 선택 사항 |
| `labels.update` | `label_id` | 이름, 색상 또는 설명 수정 |
| `labels.delete` | `label_id` | 레이블 삭제 |

CLI는 `sylvode labels list [--project <PROJECT>]`를 제공합니다.

## 다음 단계

- [이슈 개요](./index) -- 이슈 필드
- [워크플로우 상태](./workflow) -- 이슈 생명주기
- [스프린트 계획](./sprints) -- 레이블이 지정된 이슈를 스프린트로 구성
