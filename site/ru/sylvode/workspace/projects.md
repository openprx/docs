---
title: Управление проектами
description: Проекты объединяют задачи, спринты, формы и управление внутри рабочего пространства. Узнайте, как создавать проекты в Sylvode и управлять ими.
---

# Управление проектами

**Проект** находится внутри рабочего пространства и содержит задачи, спринты, формы, ресурсы и предложения управления. У каждого проекта есть **ключ** (например, `API`, `FRONT`, `OPS2`), который служит префиксом идентификаторов его задач.

## Создание проекта

В рабочем пространстве откройте **Projects** и создайте проект:

| Поле | Обязательное | Описание | Пример |
|------|--------------|----------|--------|
| Name | Да | Отображаемое имя | "Backend API" |
| Key | Да | Только заглавные буквы и цифры | "API" |
| Project type | Нет | Тип сценария, например `code_project` | `code_project` |
| Description | Нет | Краткое описание проекта | "REST API and business logic" |

Идентификатор задачи состоит из ключа и порядкового номера внутри проекта: `API-1`, `API-2` и так далее.

Проект также можно создать из шаблона сценария (`scenario_template_key`), который устанавливает свой рабочий процесс, формы и ресурсы; список шаблонов возвращает `GET /api/v1/scenario-templates`.

## Представления проекта

Веб-интерфейс предоставляет для каждого проекта следующие представления:

- **Issues** -- список с фильтрами и поиском.
- **Board** -- kanban-представление с одной колонкой на каждое состояние рабочего процесса.
- **Cycles** -- планирование спринтов. См. [Спринты](../issues/sprints).
- **Forms** -- универсальные бизнес-формы и их записи.

## Справочник API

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

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| POST | `/api/v1/workspaces/{workspace_id}/projects` | Создать проект (`key`, `name`; необязательно `description`, `type_key`, `type_settings`, `scenario_template_key`) |
| GET | `/api/v1/workspaces/{workspace_id}/projects` | Список проектов |
| GET | `/api/v1/projects/{id}` | Получить проект |
| PUT | `/api/v1/projects/{id}` | Обновить проект |
| DELETE | `/api/v1/projects/{id}` | Удалить проект |
| GET | `/api/v1/export/project/{id}` | Экспортировать проект |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | Импортировать проект |

## Инструменты MCP

| Инструмент | Обязательные параметры | Описание |
|------------|------------------------|----------|
| `projects.list` | -- | Список проектов рабочего пространства бота |
| `projects.get` | `project_id` | Получить сведения о проекте |
| `projects.create` | `key`, `name` | Создать проект |
| `projects.update` | `project_id` | Обновить имя, ключ, описание или тип |
| `projects.delete` | `project_id` | Удалить проект |

CLI `sylvode` предоставляет команды `projects list`, `projects get <ID>` и `projects create --key <KEY> --name <NAME>`; см. [CLI](../cli/).

## Следующие шаги

- [Задачи](../issues/) -- Создание задач в проектах и управление ими
- [Участники](./members) -- Роли в рабочем пространстве
