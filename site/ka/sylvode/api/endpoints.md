---
title: API endpoint-ების ცნობარი
description: Sylvode-ს ძირითადი REST API endpoint-ების ცნობარი /api/v1-ის ქვეშ -- ავთენტიფიკაცია, სამუშაო სივრცეები, წევრები, ბოტ-ტოკენები, პროექტები, issue-ები, კომენტარები, ეტიკეტები, sprint-ები, სამუშაო პროცესები, მმართველობა, AI, ატვირთვები, webhook-ები, ძიება და ადმინისტრირება.
---

# API endpoint-ების ცნობარი

ამ გვერდზე ჩამოთვლილია ძირითადი მოდულების endpoint-ები. ყველა გზა `/api/v1`-ის ქვეშაა, თუ სხვა რამ არ არის მითითებული, და ყველა მათგანი ავთენტიფიკაციას მოითხოვს, გარდა მონიშნულებისა. ფორმებს, Flow-ს, დანამატებს, პროექტის ტიპებსა და სცენარების შაბლონებს დამატებითი endpoint-ები აქვთ, რომლებიც აქ ჩამოთვლილი არ არის; ყველა მარშრუტს არეგისტრირებს `apps/api/src/main.rs`.

გზის პარამეტრები ჩაწერილია როგორც `{name}`.

## ავთენტიფიკაცია

| მეთოდი | Endpoint | აღწერა | ავთენტიფიკაცია |
|--------|----------|-------------|------|
| POST | `/api/v1/auth/register` | ანგარიშის შექმნა; ღიაა მხოლოდ მანამ, სანამ არცერთი მომხმარებელი არ არსებობს | ადმინისტრატორის ტოკენი პირველი ანგარიშის შემდეგ |
| POST | `/api/v1/auth/login` | შესვლა და ტოკენების მიღება | არა |
| POST | `/api/v1/auth/refresh` | ტოკენების წყვილის განახლება | არა (refresh ტოკენი) |
| POST | `/api/v1/auth/logout` | გასვლა | -- |
| GET | `/api/v1/auth/me` | მიმდინარე მომხმარებელი | დიახ |
| PUT | `/api/v1/auth/me/profile` | პროფილის განახლება | დიახ |
| PUT | `/api/v1/auth/me/password` | პაროლის შეცვლა | დიახ |
| GET, PUT | `/api/v1/auth/me/preferences` | შეტყობინებების პარამეტრები | დიახ |

## სამუშაო სივრცეები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/workspaces` | მომხმარებლის სამუშაო სივრცეების ჩამოთვლა |
| POST | `/api/v1/workspaces` | სამუშაო სივრცის შექმნა (`slug`, `name`) |
| GET | `/api/v1/workspaces/{id}` | სამუშაო სივრცის მიღება |
| PUT | `/api/v1/workspaces/{id}` | სამუშაო სივრცის განახლება |
| DELETE | `/api/v1/workspaces/{id}` | სამუშაო სივრცის წაშლა |
| GET | `/api/v1/workspaces/{workspace_id}/activities` | სამუშაო სივრცის აქტივობის ლენტი |

## სამუშაო სივრცის წევრები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/members` | წევრების ჩამოთვლა |
| POST | `/api/v1/workspaces/{workspace_id}/members` | წევრის დამატება (`user_id`, `role`) |
| PATCH | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | წევრის როლის შეცვლა |
| DELETE | `/api/v1/workspaces/{workspace_id}/members/{user_id}` | წევრის წაშლა |
| GET | `/api/v1/workspaces/{workspace_id}/users` | დასამატებელი მომხმარებლების ძიება |

## ბოტ-ტოკენები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/bots` | ბოტ-ტოკენების ჩამოთვლა |
| POST | `/api/v1/workspaces/{workspace_id}/bots` | ბოტ-ტოკენის შექმნა |
| DELETE | `/api/v1/workspaces/{workspace_id}/bots/{bot_id}` | ბოტ-ტოკენის გაუქმება |
| GET | `/api/v1/workspaces/{workspace_id}/bot-operation-logs` | ბოტების ოპერაციების ჩანაწერები |

## პროექტები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/projects` | პროექტების ჩამოთვლა |
| POST | `/api/v1/workspaces/{workspace_id}/projects` | პროექტის შექმნა |
| GET | `/api/v1/projects/{id}` | პროექტის მიღება |
| PUT | `/api/v1/projects/{id}` | პროექტის განახლება |
| DELETE | `/api/v1/projects/{id}` | პროექტის წაშლა |
| GET | `/api/v1/projects/{project_id}/activities` | პროექტის აქტივობის ლენტი |
| GET | `/api/v1/projects/{project_id}/board` | Kanban-დაფის მონაცემები |
| GET | `/api/v1/export/project/{id}` | პროექტის ექსპორტი |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | პროექტის იმპორტი |

## Issue-ები (სამუშაო ერთეულები)

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/issues` | Issue-ების ჩამოთვლა (`page`, `per_page`, `state`, `assignee_id`, `priority`, `label_ids`, `sort_by`, `sort_order`) |
| POST | `/api/v1/projects/{project_id}/issues` | Issue-ის შექმნა |
| GET | `/api/v1/issues/{id}` | Issue-ის მიღება UUID-ით |
| GET | `/api/v1/issues/by-identifier/{identifier}` | Issue-ის მიღება იდენტიფიკატორით, მაგალითად `API-42` |
| PUT | `/api/v1/issues/{id}` | Issue-ის განახლება |
| DELETE | `/api/v1/issues/{id}` | Issue-ის წაშლა |
| GET | `/api/v1/issues/{issue_id}/activities` | Issue-ის აქტივობის ლენტი |
| GET | `/api/v1/my/issues` | მიმდინარე მომხმარებლის issue-ები |

### Issue-ის ველები (შექმნა/განახლება)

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

## კომენტარები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/issues/{issue_id}/comments` | Issue-ის კომენტარების ჩამოთვლა |
| POST | `/api/v1/issues/{issue_id}/comments` | კომენტარის შექმნა (`content`, არასავალდებულო `mentions`) |
| PUT | `/api/v1/comments/{id}` | კომენტარის განახლება |
| DELETE | `/api/v1/comments/{id}` | კომენტარის წაშლა |

## ეტიკეტები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/labels` | სამუშაო სივრცის ეტიკეტების ჩამოთვლა |
| POST | `/api/v1/workspaces/{workspace_id}/labels` | ეტიკეტის შექმნა |
| GET | `/api/v1/projects/{project_id}/labels` | პროექტისთვის ხელმისაწვდომი ეტიკეტები |
| PUT | `/api/v1/labels/{id}` | ეტიკეტის განახლება |
| DELETE | `/api/v1/labels/{id}` | ეტიკეტის წაშლა |
| GET | `/api/v1/issues/{issue_id}/labels` | Issue-ის ეტიკეტების ჩამოთვლა |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | ეტიკეტის დამატება issue-ზე |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | რამდენიმე ეტიკეტის დამატება (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | ეტიკეტის მოხსნა issue-დან |

## Sprint-ები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/projects/{project_id}/sprints` | Sprint-ების ჩამოთვლა |
| POST | `/api/v1/projects/{project_id}/sprints` | Sprint-ის შექმნა |
| PUT | `/api/v1/sprints/{id}` | Sprint-ის განახლება |
| DELETE | `/api/v1/sprints/{id}` | Sprint-ის წაშლა |

## სამუშაო პროცესები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET, POST | `/api/v1/workspaces/{workspace_id}/workflows` | სამუშაო პროცესების ჩამოთვლა ან შექმნა |
| GET, PUT, DELETE | `/api/v1/workflows/{workflow_id}` | სამუშაო პროცესის წაკითხვა, განახლება ან წაშლა |
| GET, POST | `/api/v1/workflows/{workflow_id}/states` | მდგომარეობების ჩამოთვლა ან დამატება |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | მდგომარეობების გადალაგება |
| PUT, DELETE | `/api/v1/workflow-states/{state_id}` | მდგომარეობის განახლება ან წაშლა |
| PUT | `/api/v1/projects/{project_id}/workflow` | სამუშაო პროცესის მინიჭება პროექტისთვის |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | პროექტის მოქმედი სამუშაო პროცესი |

## წინადადებები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/proposals` | წინადადებების ჩამოთვლა (`status`, `proposal_type`, `domain`, `page`, `per_page`, `sort`) |
| POST | `/api/v1/proposals` | წინადადების შექმნა |
| GET, PATCH, DELETE | `/api/v1/proposals/{id}` | წინადადების წაკითხვა, განახლება ან წაშლა (განახლება და წაშლა მხოლოდ `draft`-ში) |
| POST | `/api/v1/proposals/{id}/submit` | Draft-ის წარდგენა (ავტორი) |
| POST | `/api/v1/proposals/{id}/start-voting` | ხმის მიცემის დაწყება (ავტორი) |
| POST | `/api/v1/proposals/{id}/archive` | დაარქივება (ავტორი ან ადმინისტრატორი) |
| GET, POST | `/api/v1/proposals/{id}/votes` | ხმების ჩამოთვლა ან ხმის მიცემა (`choice`, `reason`) |
| DELETE | `/api/v1/proposals/{id}/votes/mine` | თქვენი ხმის გაწვევა |
| GET, POST | `/api/v1/proposals/{id}/comments` | წინადადების კომენტარების ჩამოთვლა ან დამატება |
| GET, POST | `/api/v1/proposals/{id}/issues` | Issue-ების ჩამოთვლა ან დაკავშირება |
| DELETE | `/api/v1/proposals/{proposal_id}/issues/{issue_id}` | Issue-ის კავშირის გაწყვეტა |
| GET | `/api/v1/proposals/{id}/decision` | წინადადების გადაწყვეტილება |
| GET | `/api/v1/proposals/{id}/timeline`, `/api/v1/proposals/{id}/chain` | ქრონოლოგია და ჯაჭვი |

## ვეტო

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET, POST, DELETE | `/api/v1/proposals/{id}/veto` | ვეტოს წაკითხვა, გამოყენება ან გაწვევა |
| POST | `/api/v1/proposals/{id}/veto/escalation` | ვეტოს ესკალაცია (წინადადების ავტორი) |
| POST | `/api/v1/proposals/{id}/veto/escalation/vote` | ესკალაციაზე ხმის მიცემა (`overturn`) |
| GET, POST, DELETE | `/api/v1/vetoers` | ვეტოს უფლების მქონეთა ჩამოთვლა, უფლების მინიჭება ან გაუქმება |

## მმართველობა და გადაწყვეტილებები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET, PUT | `/api/v1/governance/config` | მმართველობის კონფიგურაცია პროექტის დონეზე (`project_id`) |
| GET | `/api/v1/governance/audit-logs` | მმართველობის აუდიტის ჟურნალები |
| GET | `/api/v1/decisions` | გადაწყვეტილებების ჩამოთვლა |
| GET | `/api/v1/decisions/{id}` | გადაწყვეტილების მიღება |
| GET | `/api/v1/decisions/analytics` | გადაწყვეტილებების ანალიტიკა |
| GET, POST, PATCH, DELETE | `/api/v1/proposals/{id}/impact-review` | წინადადების ზეგავლენის მიმოხილვა |
| GET | `/api/v1/impact-reviews` | ზეგავლენის მიმოხილვების ჩამოთვლა |
| GET, POST, PUT, DELETE | `/api/v1/proposal-templates`, `/api/v1/proposal-templates/{id}` | წინადადებების შაბლონები |

## ნდობის ქულები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/trust-scores` | ნდობის ქულების ჩამოთვლა |
| GET | `/api/v1/trust-scores/{user_id}` | მომხმარებლის ნდობის ქულები |
| GET | `/api/v1/trust-scores/{user_id}/history` | მომხმარებლის ქულის ისტორია |
| GET | `/api/v1/trust-scores/{user_id}/{domain}` | მომხმარებლის ქულა ერთ სფეროში |
| GET, POST | `/api/v1/trust-scores/appeals` | გასაჩივრებების ჩამოთვლა ან შეტანა (`log_id`, `reason`) |
| GET, PATCH, DELETE | `/api/v1/trust-scores/appeals/{id}` | გასაჩივრების წაკითხვა, განხილვა ან წაშლა |

## AI მონაწილეები და ამოცანები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET, POST | `/api/v1/projects/{project_id}/ai-participants` | AI მონაწილეების ჩამოთვლა ან რეგისტრაცია |
| GET, PATCH, DELETE | `/api/v1/projects/{project_id}/ai-participants/{id}` | AI მონაწილის წაკითხვა, განახლება ან წაშლა |
| GET | `/api/v1/projects/{project_id}/ai-participants/{id}/stats` | AI მონაწილის სტატისტიკა |
| GET, POST | `/api/v1/projects/{project_id}/ai/tasks` | AI ამოცანების ჩამოთვლა ან შექმნა |
| POST | `/api/v1/ai/callbacks/task/{task_id}/progress` | ამოცანის პროგრესის შეტყობინება |
| POST | `/api/v1/ai/callbacks/task/{task_id}/complete` | ამოცანის დასრულება |
| POST | `/api/v1/ai/callbacks/task/{task_id}/fail` | ამოცანის წარუმატებლად მონიშვნა |

## ფაილის ატვირთვა

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| POST | `/api/v1/upload` | ფაილის ატვირთვა (`multipart/form-data`, ველი `file`, მაქსიმუმ 50 MB) |
| GET | `/api/v1/uploads/{file_name}` | ატვირთული ფაილის ჩამოტვირთვა |

დაშვებული გაფართოებები: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`.

## Webhook-ები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/workspaces/{workspace_id}/webhooks` | Webhook-ების ჩამოთვლა |
| POST | `/api/v1/workspaces/{workspace_id}/webhooks` | Webhook-ის შექმნა (`url`, `events`; არასავალდებულო `name`, `secret`, `active`, `bot_user_id`) |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Webhook-ის მიღება |
| PATCH | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Webhook-ის განახლება |
| DELETE | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}` | Webhook-ის წაშლა |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries` | მიწოდების ჩანაწერები |
| GET | `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries/{delivery_id}` | მიწოდების ერთი ჩანაწერი |

`events` იღებს ზუსტად ამ 14 სახელს: `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed`, `comment.created`, `comment.updated`, `comment.deleted`, `label.added`, `label.removed`, `sprint.started`, `sprint.completed`, `ai.task_completed`, `ai.task_failed`. იხილეთ [სამუშაო სივრცის webhook-ები](../workspace/#webhooks).

## შეტყობინებები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/notifications` | შეტყობინებების ჩამოთვლა |
| GET | `/api/v1/notifications/unread-count` | წაუკითხავების რაოდენობა |
| PATCH ან PUT | `/api/v1/notifications/{id}/read` | ერთის წაკითხულად მონიშვნა |
| PATCH ან PUT | `/api/v1/notifications/read-all` | ყველას წაკითხულად მონიშვნა |
| DELETE | `/api/v1/notifications/{id}` | შეტყობინების წაშლა |

## ძიება

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET | `/api/v1/search?q=<query>` | ქვესტრიქონის ძიება issue-ებში, პროექტებსა და კომენტარებში (`type`, `limit`) |

## ადმინისტრირება

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| GET, POST | `/api/v1/admin/users` | მომხმარებლების ჩამოთვლა ან შექმნა (სისტემის ადმინისტრატორი) |
| GET, PUT, DELETE | `/api/v1/admin/users/{id}` | მომხმარებლის წაკითხვა, განახლება ან წაშლა (სისტემის ადმინისტრატორი) |
| PATCH | `/api/v1/admin/users/{id}/status` | მომხმარებლის ჩართვა ან გამორთვა |
| PUT | `/api/v1/admin/users/{id}/password` | მომხმარებლის პაროლის აღდგენა |
| GET | `/api/v1/admin/stats` | სისტემის სტატისტიკა |

## ჯანმრთელობა

ეს ორი გზა `/api/v1`-ის გარეთაა.

| მეთოდი | Endpoint | აღწერა | ავთენტიფიკაცია |
|--------|----------|-------------|------|
| GET | `/health` | სიცოცხლისუნარიანობა | არა |
| GET | `/ready` | მზადყოფნა, მონაცემთა ბაზის ping-ის ჩათვლით | არა |

## შემდეგი ნაბიჯები

- [ავთენტიფიკაცია](./authentication) -- ტოკენები
- [API-ს მიმოხილვა](./index) -- პასუხის ფორმატი და შეთანხმებები
- [MCP სერვერი](../mcp-server/) -- AI-სთვის მოსახერხებელი ინტერფეისი
