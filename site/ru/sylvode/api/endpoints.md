---
title: Справочник эндпоинтов API
description: Справочник по основным эндпоинтам REST API Sylvode под /api/v1 -- аутентификация, рабочие пространства, участники, токены ботов, проекты, задачи, комментарии, метки, спринты, рабочие процессы, управление, AI, загрузка файлов, webhook, поиск и администрирование.
---

# Справочник эндпоинтов API

На этой странице перечислены эндпоинты основных модулей. Все пути находятся под `/api/v1`, если не указано иное, и все требуют аутентификации, кроме отмеченных. У форм, Flow, плагинов, типов проектов и шаблонов сценариев есть и другие эндпоинты, которые здесь не перечислены; все маршруты регистрирует `apps/api/src/main.rs`.

Параметры пути записываются как `{name}`.

## Аутентификация

| Метод | Эндпоинт | Описание | Аутентификация |
|-------|----------|----------|----------------|
| POST | `/api/v1/auth/register` | Создать учётную запись; открыт, только пока нет ни одного пользователя | Токен администратора после первой учётной записи |
| POST | `/api/v1/auth/login` | Войти и получить токены | Нет |
| POST | `/api/v1/auth/refresh` | Обновить пару токенов | Нет (токен обновления) |
| POST | `/api/v1/auth/logout` | Выйти | -- |
| GET | `/api/v1/auth/me` | Текущий пользователь | Да |
| PUT | `/api/v1/auth/me/profile` | Обновить профиль | Да |
| PUT | `/api/v1/auth/me/password` | Сменить пароль | Да |
| GET, PUT | `/api/v1/auth/me/preferences` | Настройки уведомлений | Да |

## Рабочие пространства

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/workspaces` | Список рабочих пространств пользователя |
| POST | `/api/v1/workspaces` | Создать рабочее пространство (`slug`, `name`) |
| GET | `/api/v1/workspaces/{id}` | Получить рабочее пространство |
| PUT | `/api/v1/workspaces/{id}` | Обновить рабочее пространство |
| DELETE | `/api/v1/workspaces/{id}` | Удалить рабочее пространство |
| GET | `/api/v1/workspaces/{workspace_id}/activities` | Лента активности рабочего пространства |

## Участники рабочего пространства

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | Список участников |
| POST | `/api/v1/workspaces/{workspace_id}/members` | Добавить участника (`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Изменить роль участника |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | Удалить участника |
| GET | `/api/v1/workspaces/{workspace_id}/users` | Поиск пользователей для добавления |

## Токены ботов

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/workspaces/{workspace_id}/bots` | Список токенов ботов |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | Создать токен бота |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | Отозвать токен бота |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | Записи операций ботов |

## Проекты

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/workspaces/{workspace_id}/projects` | Список проектов |
| POST | `/api/v1/workspaces/{workspace_id}/projects` | Создать проект |
| GET | `/api/v1/projects/{id}` | Получить проект |
| PUT | `/api/v1/projects/{id}` | Обновить проект |
| DELETE | `/api/v1/projects/{id}` | Удалить проект |
| GET | `/api/v1/projects/{project_id}/activities` | Лента активности проекта |
| GET | `/api/v1/projects/{project_id}/board` | Данные kanban-доски |
| GET | `/api/v1/export/project/{id}` | Экспортировать проект |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | Импортировать проект |

## Задачи (рабочие элементы)

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/projects/{project_id}/issues` | Список задач (`page`, `per_page`, `state`, `assignee_id`, `priority`, `label_ids`, `sort_by`, `sort_order`) |
| POST | `/api/v1/projects/{project_id}/issues` | Создать задачу |
| GET | `/api/v1/issues/{id}` | Получить задачу по UUID |
| GET | `/api/v1/issues/by-identifier/{identifier}` | Получить задачу по идентификатору, например `API-42` |
| PUT | `/api/v1/issues/{id}` | Обновить задачу |
| DELETE | `/api/v1/issues/{id}` | Удалить задачу |
| GET | `/api/v1/issues/{issue_id}/activities` | Лента активности задачи |
| GET | `/api/v1/my/issues` | Задачи текущего пользователя |

### Поля задачи (создание/обновление)

```json
{
  "title": "string (required on create)",
  "description": "string",
  "state": "a state key of the project's effective workflow",
  "priority": "low | medium | high | urgent",
  "assignee_id": "uuid",
  "sprint_id": "uuid",
  "due_at": "date-time"
}
```

## Комментарии

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/issues/{issue_id}/comments` | Список комментариев к задаче |
| POST | `/api/v1/issues/{issue_id}/comments` | Создать комментарий (`content`, необязательно `mentions`) |
| PUT | `/api/v1/comments/{id}` | Обновить комментарий |
| DELETE | `/api/v1/comments/{id}` | Удалить комментарий |

## Метки

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/workspaces/{workspace_id}/labels` | Список меток рабочего пространства |
| POST | `/api/v1/workspaces/{workspace_id}/labels` | Создать метку |
| GET | `/api/v1/projects/{project_id}/labels` | Метки, доступные проекту |
| PUT | `/api/v1/labels/{id}` | Обновить метку |
| DELETE | `/api/v1/labels/{id}` | Удалить метку |
| GET | `/api/v1/issues/{issue_id}/labels` | Список меток задачи |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | Добавить метку к задаче |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | Добавить несколько меток (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | Удалить метку из задачи |

## Спринты

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/projects/{project_id}/sprints` | Список спринтов |
| POST | `/api/v1/projects/{project_id}/sprints` | Создать спринт |
| PUT | `/api/v1/sprints/{id}` | Обновить спринт |
| DELETE | `/api/v1/sprints/{id}` | Удалить спринт |

## Рабочие процессы

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET, POST | `/api/v1/workspaces/{workspace_id}/workflows` | Список или создание рабочих процессов |
| GET, PUT, DELETE | `/api/v1/workflows/{workflow_id}` | Прочитать, обновить или удалить рабочий процесс |
| GET, POST | `/api/v1/workflows/{workflow_id}/states` | Список или добавление состояний |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | Изменить порядок состояний |
| PUT, DELETE | `/api/v1/workflow-states/{state_id}` | Обновить или удалить состояние |
| PUT | `/api/v1/projects/{project_id}/workflow` | Назначить рабочий процесс проекту |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | Действующий рабочий процесс проекта |

## Предложения

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/proposals` | Список предложений (`status`, `proposal_type`, `domain`, `page`, `per_page`, `sort`) |
| POST | `/api/v1/proposals` | Создать предложение |
| GET, PATCH, DELETE | `/api/v1/proposals/{id}` | Прочитать, обновить или удалить предложение (обновление и удаление — только в `draft`) |
| POST | `/api/v1/proposals/{id}/submit` | Подать черновик (автор) |
| POST | `/api/v1/proposals/{id}/start-voting` | Запустить голосование (автор) |
| POST | `/api/v1/proposals/{id}/archive` | Архивировать (автор или администратор) |
| GET, POST | `/api/v1/proposals/{id}/votes` | Список голосов или подача голоса (`choice`, `reason`) |
| DELETE | `/api/v1/proposals/{id}/votes/mine` | Отозвать свой голос |
| GET, POST | `/api/v1/proposals/{id}/comments` | Список или добавление комментариев к предложению |
| GET, POST | `/api/v1/proposals/{id}/issues` | Список или связывание задач |
| DELETE | `/api/v1/proposals/{proposal_id}/issues/{issue_id}` | Отвязать задачу |
| GET | `/api/v1/proposals/{id}/decision` | Решение по предложению |
| GET | `/api/v1/proposals/{id}/timeline`, `/api/v1/proposals/{id}/chain` | Хронология и цепочка |

## Вето

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET, POST, DELETE | `/api/v1/proposals/{id}/veto` | Прочитать, наложить или отозвать вето |
| POST | `/api/v1/proposals/{id}/veto/escalation` | Эскалировать вето (автор предложения) |
| POST | `/api/v1/proposals/{id}/veto/escalation/vote` | Голосовать по эскалации (`overturn`) |
| GET, POST, DELETE | `/api/v1/vetoers` | Список, предоставление или отзыв права вето |

## Управление и решения

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET, PUT | `/api/v1/governance/config` | Конфигурация управления для проекта (`project_id`) |
| GET | `/api/v1/governance/audit-logs` | Журналы аудита управления |
| GET | `/api/v1/decisions` | Список решений |
| GET | `/api/v1/decisions/{id}` | Получить решение |
| GET | `/api/v1/decisions/analytics` | Аналитика решений |
| GET, POST, PATCH, DELETE | `/api/v1/proposals/{id}/impact-review` | Оценка влияния предложения |
| GET | `/api/v1/impact-reviews` | Список оценок влияния |
| GET, POST, PUT, DELETE | `/api/v1/proposal-templates`, `/api/v1/proposal-templates/{id}` | Шаблоны предложений |

## Оценки доверия

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/trust-scores` | Список оценок доверия |
| GET | `/api/v1/trust-scores/{user_id}` | Оценки доверия пользователя |
| GET | `/api/v1/trust-scores/{user_id}/history` | История оценок пользователя |
| GET | `/api/v1/trust-scores/{user_id}/{domain}` | Оценка пользователя в одном домене |
| GET, POST | `/api/v1/trust-scores/appeals` | Список или подача апелляций (`log_id`, `reason`) |
| GET, PATCH, DELETE | `/api/v1/trust-scores/appeals/{id}` | Прочитать, рассмотреть или удалить апелляцию |

## AI-участники и задачи

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET, POST | `/api/v1/projects/{project_id}/ai-participants` | Список или регистрация AI-участников |
| GET, PATCH, DELETE | `/api/v1/projects/{project_id}/ai-participants/{id}` | Прочитать, обновить или удалить AI-участника |
| GET | `/api/v1/projects/{project_id}/ai-participants/{id}/stats` | Статистика AI-участника |
| GET, POST | `/api/v1/projects/{project_id}/ai/tasks` | Список или создание AI-задач |
| POST | `/api/v1/ai/callbacks/task/{task_id}/progress` | Сообщить о ходе выполнения задачи |
| POST | `/api/v1/ai/callbacks/task/{task_id}/complete` | Завершить задачу |
| POST | `/api/v1/ai/callbacks/task/{task_id}/fail` | Отметить задачу как неудавшуюся |

## Загрузка файлов

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| POST | `/api/v1/upload` | Загрузить файл (`multipart/form-data`, поле `file`, не более 50 MB) |
| GET | `/api/v1/uploads/{file_name}` | Скачать загруженный файл |

Допустимые расширения: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`.

## Webhook

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/workspaces/{workspace_id}/webhooks` | Список webhook |
| POST | `/api/v1/workspaces/{workspace_id}/webhooks` | Создать webhook (`url`, `events`; необязательно `name`, `secret`, `active`, `bot_user_id`) |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Получить webhook |
| PATCH | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Обновить webhook |
| DELETE | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Удалить webhook |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` | Записи доставок |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries/{delivery_id}` | Одна запись доставки |

`events` принимает ровно эти 14 имён: `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`. См. [Webhook рабочего пространства](../workspace/#webhooks).

## Уведомления

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/notifications` | Список уведомлений |
| GET | `/api/v1/notifications/unread-count` | Число непрочитанных |
| PATCH или PUT | `/api/v1/notifications/{id}/read` | Отметить одно как прочитанное |
| PATCH или PUT | `/api/v1/notifications/read-all` | Отметить все как прочитанные |
| DELETE | `/api/v1/notifications/{id}` | Удалить уведомление |

## Поиск

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/api/v1/search?q=<query>` | Поиск по подстроке в задачах, проектах и комментариях (`type`, `limit`) |

## Администрирование

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET, POST | `/api/v1/admin/users` | Список или создание пользователей (системный администратор) |
| GET, PUT, DELETE | `/api/v1/admin/users/{id}` | Прочитать, обновить или удалить пользователя (системный администратор) |
| PATCH | `/api/v1/admin/users/{id}/status` | Включить или отключить пользователя |
| PUT | `/api/v1/admin/users/{id}/password` | Сбросить пароль пользователя |
| GET | `/api/v1/admin/stats` | Системная статистика |

## Работоспособность

Эти два пути находятся вне `/api/v1`.

| Метод | Эндпоинт | Описание | Аутентификация |
|-------|----------|----------|----------------|
| GET | `/health` | Проверка активности (liveness) | Нет |
| GET | `/ready` | Проверка готовности (readiness), включая ping базы данных | Нет |

## Следующие шаги

- [Аутентификация](./authentication) -- Токены
- [Обзор API](./index) -- Формат ответа и соглашения
- [MCP-сервер](../mcp-server/) -- Удобный для AI интерфейс
