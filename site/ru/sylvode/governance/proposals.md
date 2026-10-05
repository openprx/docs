---
title: Предложения
description: Создавайте, обсуждайте, подавайте предложения управления в Sylvode и голосуйте по ним. Типы предложений, шаблоны циклов, шаблоны, комментарии и связанные задачи.
---

# Предложения

Предложения — точка входа для решений по управлению в Sylvode. Предложение описывает изменение или решение, требующее мнения команды, и проходит фиксированный жизненный цикл: от черновика через голосование к решению.

## Жизненный цикл предложения

```mermaid
graph LR
    DRAFT["draft"] -->|submit| OPEN["open"]
    OPEN -->|start-voting or discussion window ends| VOTING["voting"]
    VOTING -->|voting window ends| APPROVED["approved"]
    VOTING -->|voting window ends| REJECTED["rejected"]
    OPEN -->|veto| VETOED["vetoed"]
    VOTING -->|veto| VETOED
```

| Статус | Как предложение туда попадает |
|--------|-------------------------------|
| `draft` | Создано. Редактировать можно только черновики. |
| `open` | Автор подаёт его (`POST /proposals/{id}/submit`). Начинается окно обсуждения. |
| `voting` | Автор запускает голосование (`POST /proposals/{id}/start-voting`), либо worker переводит предложение, когда окно обсуждения истекло. |
| `approved` / `rejected` | Worker подводит итоги голосования после истечения окна голосования и записывает решение. |
| `vetoed` | Обладатель права вето в одном из доменов предложения накладывает вето, пока оно находится в статусе `open` или `voting`. |
| `archived` | Автор или администратор архивирует его (`POST /proposals/{id}/archive`). |

### Шаблоны циклов {#cycle-templates}

Шаблон цикла задаёт окна обсуждения и голосования:

| `cycle_template` | Обсуждение | Голосование |
|------------------|-----------:|------------:|
| `rapid` | 1 час | 1 час |
| `fast` | 24 часа | 24 часа |
| `standard` | 72 часа | 48 часов |
| `critical` | 168 часов | 72 часа |

Если шаблон не указан, значение по умолчанию зависит от типа предложения: `standard` для `architecture` и `resource`, `critical` для `governance`, `rapid` для остальных.

## Создание предложения

### Через веб-интерфейс

Откройте **Proposals** и создайте новое предложение, указав заголовок, тип, содержание и домены.

### Через API

```bash
curl -X POST http://localhost:8081/api/v1/proposals \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "title": "Adopt TypeScript for frontend modules",
    "proposal_type": "architecture",
    "content": "Migrate frontend modules from JavaScript to TypeScript for better type safety.",
    "domains": ["frontend"],
    "voting_rule": "simple_majority"
  }'
```

| Поле | Обязательное | Значения |
|------|--------------|----------|
| `title` | Да | -- |
| `proposal_type` | Да | `feature`, `architecture`, `priority`, `resource`, `governance`, `bugfix` |
| `content` | Да | Текст предложения |
| `domains` | Да | Хотя бы один домен решений |
| `voting_rule` | Нет | `simple_majority` (по умолчанию), `absolute_majority`, `consensus` |
| `cycle_template` | Нет | `rapid`, `fast`, `standard`, `critical` |
| `template_id` | Нет | Шаблон предложения, из которого заполняются поля |
| `workspace_id` | Нет | Нужен, только если его нельзя вывести из шаблона или из единственного рабочего пространства автора |

### Через MCP

```json
{
  "method": "tools/call",
  "params": {
    "name": "proposals.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "title": "Adopt TypeScript for frontend modules",
      "content": "Migrate frontend modules from JavaScript to TypeScript."
    }
  }
}
```

## Шаблоны предложений

Шаблоны стандартизируют предложения в рамках проекта. У шаблона есть `name`, необязательные `description` и `template_type`, JSON-поле `content` и флаги `is_default` / `is_active`. Шаблонами управляют через `/api/v1/proposal-templates` и на странице **Proposal templates**. Неактивный шаблон нельзя использовать для создания предложения.

## Связывание предложений с задачами

`POST /api/v1/proposals/{id}/issues` с `issue_id` связывает задачу с предложением; `GET` возвращает список связанных задач, а `DELETE /api/v1/proposals/{proposal_id}/issues/{issue_id}` удаляет связь. Связи хранятся в `proposal_issue_links`.

## Комментарии к предложениям

У каждого предложения есть собственная ветка обсуждения, отдельная от комментариев к задачам. Комментарий содержит `content` и `comment_type`: `support`, `concern`, `objection`, `amendment` или `general`.

```bash
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"comment_type": "concern", "content": "What about the build time?"}'
```

## Инструменты MCP

| Инструмент | Обязательные параметры | Описание |
|------------|------------------------|----------|
| `proposals.list` | `project_id` | Список предложений; необязательные фильтры `status`, `proposal_type`, `domain` |
| `proposals.get` | `proposal_id` | Получить сведения о предложении |
| `proposals.create` | `title`, `content`, `project_id` | Создать предложение в статусе черновика |
| `proposals.create_from_result` | `check_result_id` | Создать предложение из результата проверки |

## Следующие шаги

- [Голосование и решения](./voting) -- Как подсчитываются голоса и записываются решения
- [Оценки доверия](./trust-scores) -- Как оценки доверия задают вес голосов
- [Обзор управления](./index) -- Все модули управления
