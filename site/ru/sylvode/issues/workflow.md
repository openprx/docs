---
title: Состояния рабочего процесса
description: Задачи Sylvode следуют рабочему процессу. Узнайте о встроенных состояниях, пользовательских рабочих процессах, о том, как определяется действующий рабочий процесс, и о kanban-доске.
---

# Состояния рабочего процесса

У каждой задачи в Sylvode есть **состояние**, отражающее её положение в рабочем процессе. Kanban-доска показывает по одной колонке на каждое состояние.

Sylvode поставляется со встроенным системным рабочим процессом из четырёх состояний и поддерживает пользовательские рабочие процессы. Рабочий процесс, применяемый к проекту, — его **действующий рабочий процесс** — определяется по проекту, затем по рабочему пространству, затем по системному значению по умолчанию.

## Встроенные состояния

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> DN["Done"]
```

| Состояние | Ключ | Категория | Начальное | Конечное |
|-----------|------|-----------|-----------|----------|
| Backlog | `backlog` | `active` | да | нет |
| Todo | `todo` | `active` | нет | нет |
| In Progress | `in_progress` | `active` | нет | нет |
| Done | `done` | `done` | нет | да |

Системный рабочий процесс по умолчанию изменить нельзя. Чтобы изменить состояния, создайте пользовательский рабочий процесс. Его категория `done` задаётся миграцией, которая его создаёт; создаваемые вами состояния выбирают категорию из перечисленных в разделе [Пользовательские рабочие процессы](#custom-workflows).

## Смена состояния

API проверяет только то, что новое состояние принадлежит действующему рабочему процессу проекта; он не ограничивает, какое состояние может следовать за каким. Любое состояние можно установить из любого другого.

Если передано состояние, не входящее в действующий рабочий процесс, запрос отклоняется с конвертом ошибки, у которого `code` равен `400`, а сообщение перечисляет допустимые состояния (`state must be one of: ...`).

## Пользовательские рабочие процессы {#custom-workflows}

Действующий рабочий процесс проекта определяется в следующем порядке:

```
Project workflow  >  Workspace workflow  >  System default
```

Рабочие процессы создаются в рабочем пространстве и назначаются проектам; в REST API нет эндпоинта, назначающего рабочий процесс всему рабочему пространству. Пользовательские рабочие процессы хранятся в таблицах `workflows` и `workflow_states` (миграция `0024_workflow_config.sql`).

Каждое состояние имеет следующие свойства:

| Поле | Тип | Описание |
|------|-----|----------|
| `key` | string | Машиночитаемый идентификатор (например, `in_review`), уникальный в пределах рабочего процесса |
| `display_name` | string | Удобочитаемое имя (например, "In Review") |
| `category` | string | `unstarted`, `active`, `completed` или `cancelled` (по умолчанию `active`) |
| `position` | integer | Порядок отображения, уникальный в пределах рабочего процесса |
| `color` | string | Цвет значка состояния |
| `is_initial` | boolean | Является ли это состояние состоянием по умолчанию для новых задач |
| `is_terminal` | boolean | Означает ли это состояние завершение |

### Создание пользовательского рабочего процесса через API

**Шаг 1 -- Создайте рабочий процесс в рабочем пространстве:**

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/workflows \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Engineering Flow",
    "description": "Adds review and QA states"
  }'
```

**Шаг 2 -- Добавьте состояния в рабочий процесс:**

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

**Шаг 3 -- Назначьте рабочий процесс проекту:**

```bash
curl -X PUT http://localhost:8081/api/v1/projects/<project_id>/workflow \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"workflow_id": "<workflow_id>"}'
```

Передача `"workflow_id": null` удаляет собственный рабочий процесс проекта, и снова применяется рабочий процесс рабочего пространства или системный.

### Эндпоинты рабочих процессов

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| POST | `/api/v1/workspaces/{workspace_id}/workflows` | Создать рабочий процесс (`name`, необязательно `description`) |
| GET | `/api/v1/workspaces/{workspace_id}/workflows` | Список рабочих процессов |
| GET / PUT / DELETE | `/api/v1/workflows/{workflow_id}` | Прочитать, обновить или удалить рабочий процесс |
| GET / POST | `/api/v1/workflows/{workflow_id}/states` | Список состояний или добавление состояний |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | Изменить порядок состояний (`state_ids`) |
| PUT / DELETE | `/api/v1/workflow-states/{state_id}` | Обновить или удалить состояние |
| PUT | `/api/v1/projects/{project_id}/workflow` | Назначить рабочий процесс проекту (`workflow_id`) |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | Прочитать действующий рабочий процесс проекта |

В веб-интерфейсе рабочими процессами управляют в разделе **Workspace → Workflows**.

### Пример: инженерный рабочий процесс из 6 состояний

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> IR["In Review"]
    IR --> QA["QA"]
    QA --> DN["Done"]
```

| Состояние | Ключ | Категория | Начальное | Конечное |
|-----------|------|-----------|-----------|----------|
| Backlog | `backlog` | `unstarted` | да | нет |
| Todo | `todo` | `unstarted` | нет | нет |
| In Progress | `in_progress` | `active` | нет | нет |
| In Review | `in_review` | `active` | нет | нет |
| QA | `qa` | `active` | нет | нет |
| Done | `done` | `completed` | нет | да |

## Kanban-доска

Представление **Board** проекта показывает задачи в виде карточек, по одной колонке на каждое состояние действующего рабочего процесса, в порядке состояний. `GET /api/v1/projects/{project_id}/board` возвращает данные доски.

## Изменение состояния через API

```bash
# Move an issue to "in_progress"
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"state": "in_progress"}'
```

## Изменение состояния через MCP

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

## Уровни приоритета

| Приоритет | Значение |
|-----------|----------|
| Низкий | `low` |
| Средний | `medium` (по умолчанию) |
| Высокий | `high` |
| Срочный | `urgent` |

## Следующие шаги

- [Планирование спринтов](./sprints) -- Распределение задач по спринтам
- [Метки](./labels) -- Категоризация задач
- [Обзор задач](./index) -- Поля задачи
