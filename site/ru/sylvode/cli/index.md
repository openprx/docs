---
title: Справочник CLI
description: Справочник командной строки Sylvode для управления проектами, рабочими элементами, комментариями, метками и спринтами напрямую из терминала.
---

# Справочник CLI

Sylvode включает интерфейс командной строки, встроенный в бинарный файл `mcp-server`. Помимо запуска MCP-сервера, он предоставляет команды для управления проектами, рабочими элементами, комментариями, метками, спринтами и многим другим прямо из терминала.

## Установка

CLI доступен как часть крейта `mcp-server`. После сборки бинарный файл называется `mcp-server`.

```bash
cargo build --release -p mcp-server
```

## Глобальные флаги

Эти флаги применяются ко всем командам:

| Флаг | Описание | По умолчанию |
|------|----------|-------------|
| `--api-url <URL>` | Эндпоинт API-сервера | `http://localhost:8080` |
| `--bot-token <TOKEN>` | Токен аутентификации (префикс `opr_`) | — |
| `--workspace-id <UUID>` | Контекст рабочего пространства для операций | — |
| `--format json\|table` | Формат вывода | `table` |

Вы также можете установить их через переменные окружения:

```bash
export OPENPR_API_URL=http://localhost:8080
export OPENPR_BOT_TOKEN=opr_your_token_here
export OPENPR_WORKSPACE_ID=your-workspace-uuid
```

## Команды

### serve — Запуск MCP-сервера

Запускает MCP-сервер для интеграции AI-инструментов.

```bash
# Транспорт HTTP (по умолчанию)
mcp-server serve --transport http --port 8090

# Транспорт stdio (для прямой интеграции)
mcp-server serve --transport stdio
```

### projects — Управление проектами

```bash
# Список всех проектов в рабочем пространстве
mcp-server projects list --format table

# Получить детали конкретного проекта
mcp-server projects get <project_id>

# Создать новый проект
mcp-server projects create --name "My Project" --key "MP"
```

### work-items — Управление рабочими элементами

```bash
# Список рабочих элементов с фильтрами
mcp-server work-items list --project-id <id> --state todo
mcp-server work-items list --project-id <id> --state in_progress --assignee-id <user_id>

# Получить конкретный рабочий элемент
mcp-server work-items get <id>

# Создать рабочий элемент
mcp-server work-items create --project-id <id> --title "Fix bug" --state todo
mcp-server work-items create --project-id <id> --title "New feature" --state backlog --priority high

# Обновить рабочий элемент
mcp-server work-items update <id> --state in_progress --assignee-id <user_id>
mcp-server work-items update <id> --state done --priority low

# Поиск рабочих элементов по тексту
mcp-server work-items search --query "authentication"
```

### comments — Управление комментариями

```bash
# Список комментариев к рабочему элементу
mcp-server comments list --work-item-id <id>

# Добавить комментарий
mcp-server comments create --work-item-id <id> --content "Fixed in commit abc123"
```

### labels — Управление метками

```bash
# Список меток уровня рабочего пространства
mcp-server labels list --workspace

# Список меток уровня проекта
mcp-server labels list --project-id <id>
```

### sprints — Управление спринтами

```bash
# Список спринтов для проекта
mcp-server sprints list --project-id <id>
```

### search — Глобальный поиск

```bash
# Поиск по всем сущностям
mcp-server search --query "bug"
```

### files — Вложения файлов

```bash
# Загрузить файл к рабочему элементу
mcp-server files upload --work-item-id <id> --path ./screenshot.png
```

## Примеры использования

### Типичный рабочий процесс

```bash
# Настройка учётных данных
export OPENPR_API_URL=https://sylvode.example.com
export OPENPR_BOT_TOKEN=opr_abc123
export OPENPR_WORKSPACE_ID=550e8400-e29b-41d4-a716-446655440000

# Список проектов
mcp-server projects list

# Просмотр задач в состоянии todo для проекта
mcp-server work-items list --project-id <id> --state todo --format table

# Взять рабочий элемент в работу
mcp-server work-items update <item_id> --state in_progress --assignee-id <your_user_id>

# Добавить комментарий по завершению
mcp-server comments create --work-item-id <item_id> --content "Completed. See PR #42."

# Отметить как выполненное
mcp-server work-items update <item_id> --state done
```

### Вывод JSON для скриптов

Используйте `--format json` для получения машиночитаемого вывода, подходящего для передачи в `jq` или другие инструменты:

```bash
# Получить все задачи в работе в формате JSON
mcp-server work-items list --project-id <id> --state in_progress --format json

# Подсчёт задач по состоянию
mcp-server work-items list --project-id <id> --format json | jq '.[] | .state' | sort | uniq -c
```

## Смотрите также

- [MCP-сервер](../mcp-server/) — интеграция MCP-инструментов для AI-агентов
- [Справочник API](../api/) — полная документация REST API
- [Состояния рабочего процесса](../issues/workflow) — управление состояниями задач и пользовательские рабочие процессы
