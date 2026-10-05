---
title: Задачи и отслеживание
description: Задачи (рабочие элементы) Sylvode — основная единица работы. Отслеживайте задачи, ошибки и функции с помощью состояний, приоритетов, исполнителей, спринтов, меток и комментариев.
---

# Задачи и отслеживание

Задачи, также называемые рабочими элементами (work items), — основная единица работы в Sylvode. Они представляют поручения, ошибки, функции или любую другую отслеживаемую часть работы в проекте.

## Поля задачи

| Поле | Имя в API | Обязательное | Описание |
|------|-----------|--------------|----------|
| Заголовок | `title` | Да | Краткое описание работы |
| Описание | `description` | Нет | Подробное описание |
| Состояние | `state` | Нет | Состояние действующего рабочего процесса проекта (см. [Рабочий процесс](./workflow)); по умолчанию — состояние проекта по умолчанию |
| Приоритет | `priority` | Нет | `low`, `medium`, `high` или `urgent`; по умолчанию `medium` |
| Исполнитель | `assignee_id` | Нет | Пользователь, ответственный за задачу, — человек или бот |
| Спринт | `sprint_id` | Нет | Спринт, к которому относится задача |
| Срок | `due_at` | Нет | Целевая дата завершения |
| Метки | -- | Нет | Добавляются через эндпоинты меток (см. [Метки](./labels)) |

## Идентификаторы задач

У каждой задачи есть удобочитаемый идентификатор, состоящий из ключа проекта и порядкового номера внутри проекта:

```
API-1, API-2, API-3, ...
FRONT-1, FRONT-2, ...
```

`GET /api/v1/issues/by-identifier/{identifier}` и инструмент MCP `work_items.get_by_identifier` находят задачу по идентификатору.

## Создание задач

### Через веб-интерфейс

1. Откройте представление **Issues** вашего проекта.
2. Создайте задачу и заполните заголовок и необязательные поля.
3. Сохраните.

### Через REST API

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

### Через MCP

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

### Через CLI

```bash
sylvode work-items create --project <project_uuid> --title "Implement user settings page" --state todo
```

## Комментарии

```bash
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"content": "Fixed in commit abc123. Ready for review."}'
```

Комментарии могут содержать `mentions` (UUID пользователей). Они также доступны через инструменты MCP `comments.create`, `comments.list` и `comments.delete`, а также через `sylvode comments list|create`.

## Лента активности

Изменения записываются в ленты активности, которые можно читать для задачи, проекта и рабочего пространства:

| Эндпоинт | Область |
|----------|---------|
| `GET /api/v1/issues/{issue_id}/activities` | Одна задача |
| `GET /api/v1/projects/{project_id}/activities` | Один проект |
| `GET /api/v1/workspaces/{workspace_id}/activities` | Одно рабочее пространство |

## Загрузка файлов

`POST /api/v1/upload` принимает `multipart/form-data` с полем `file` размером до 50 MB:

```bash
curl -X POST http://localhost:8081/api/v1/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@screenshot.png"
```

Или через MCP, с содержимым в кодировке base64:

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

Допустимые расширения: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`. Инструменты MCP `work_items.create`, `work_items.update` и `comments.create` принимают аргумент `attachments`.

## Поиск

`GET /api/v1/search` находит задачи (заголовок и описание), проекты (имя, ключ и описание) и комментарии по подстроке без учёта регистра:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/search?q=authentication&type=issue&limit=20"
```

`type` принимает значения `issue`, `project` или `comment` (если не указан — все три), а `limit` по умолчанию равен 50, максимум — 100. Инструмент MCP `search.all` и команда `sylvode search <QUERY>` используют тот же поиск; `work_items.search` ищет рабочие элементы во всех проектах, доступных вызывающему.

## Инструменты MCP

| Инструмент | Обязательные параметры | Описание |
|------------|------------------------|----------|
| `work_items.list` | `project_id` | Список задач проекта с фильтрами и пагинацией |
| `work_items.get` | `work_item_id` | Получить задачу по UUID |
| `work_items.get_by_identifier` | `identifier` | Получить задачу по идентификатору (например, `API-42`) |
| `work_items.create` | `project_id`, `title` | Создать задачу |
| `work_items.update` | `work_item_id` | Обновить задачу |
| `work_items.delete` | `work_item_id` | Удалить задачу |
| `work_items.search` | `query` | Поиск задач |
| `comments.create` | `work_item_id`, `content` | Добавить комментарий |
| `comments.list` | `work_item_id` | Список комментариев |
| `comments.delete` | `comment_id` | Удалить комментарий |
| `files.upload` | `filename`, `content_base64` | Загрузить файл |

## Следующие шаги

- [Состояния рабочего процесса](./workflow) -- Жизненный цикл задачи
- [Планирование спринтов](./sprints) -- Распределение задач по спринтам
- [Метки](./labels) -- Категоризация задач
