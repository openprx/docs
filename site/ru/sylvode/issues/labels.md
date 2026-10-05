---
title: Метки
description: Упорядочивайте и категоризируйте задачи с помощью цветных меток в Sylvode. Метки принадлежат рабочему пространству и могут использоваться в задачах всех его проектов.
---

# Метки

Метки служат для категоризации и фильтрации задач. У каждой метки есть имя, цвет и необязательное описание. Метки принадлежат **рабочему пространству**: их может использовать любой проект этого рабочего пространства, а запрос меток проекта возвращает метки его рабочего пространства.

## Создание меток

### Через API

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

`name` обязателен; `color` и `description` необязательны.

### Через MCP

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

## Примеры схем меток

Это лишь рекомендации; Sylvode не создаёт метки за вас.

### По типу

| Метка | Цвет | Описание |
|-------|------|----------|
| `bug` | `#ef4444` (красный) | Что-то сломано |
| `feature` | `#3b82f6` (синий) | Запрос новой функции |
| `enhancement` | `#8b5cf6` (фиолетовый) | Улучшение существующей функции |
| `documentation` | `#06b6d4` (голубой) | Обновления документации |
| `refactor` | `#f59e0b` (янтарный) | Рефакторинг кода |

### По приоритету

| Метка | Цвет | Описание |
|-------|------|----------|
| `P0-critical` | `#dc2626` (красный) | Продакшен не работает |
| `P1-high` | `#ea580c` (оранжевый) | Сломана крупная функция |
| `P2-medium` | `#eab308` (жёлтый) | Некритичная проблема |
| `P3-low` | `#22c55e` (зелёный) | Было бы неплохо |

## Добавление меток к задачам

### Через API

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

### Через MCP

| Инструмент | Обязательные параметры | Описание |
|------------|------------------------|----------|
| `work_items.add_label` | `work_item_id`, `label_id` | Добавить одну метку |
| `work_items.add_labels` | `work_item_id`, `label_ids` | Добавить несколько меток |
| `work_items.remove_label` | `work_item_id`, `label_id` | Удалить метку |
| `work_items.list_labels` | `work_item_id` | Список меток задачи |

## Эндпоинты меток

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| POST | `/api/v1/workspaces/{workspace_id}/labels` | Создать метку |
| GET | `/api/v1/workspaces/{workspace_id}/labels` | Список меток рабочего пространства |
| GET | `/api/v1/projects/{project_id}/labels` | Список меток, доступных проекту |
| PUT | `/api/v1/labels/{id}` | Обновить метку |
| DELETE | `/api/v1/labels/{id}` | Удалить метку |
| GET | `/api/v1/issues/{issue_id}/labels` | Список меток задачи |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | Добавить метку к задаче |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | Добавить несколько меток (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | Удалить метку из задачи |

## Инструменты MCP для управления метками

| Инструмент | Обязательные параметры | Описание |
|------------|------------------------|----------|
| `labels.list` | -- | Список меток рабочего пространства |
| `labels.list_by_project` | `project_id` | Список меток, доступных проекту |
| `labels.create` | `name` | Создать метку; `color` необязателен |
| `labels.update` | `label_id` | Обновить имя, цвет или описание |
| `labels.delete` | `label_id` | Удалить метку |

CLI предоставляет команду `sylvode labels list [--project <PROJECT>]`.

## Следующие шаги

- [Обзор задач](./index) -- Поля задачи
- [Состояния рабочего процесса](./workflow) -- Жизненный цикл задачи
- [Планирование спринтов](./sprints) -- Распределение помеченных задач по спринтам
