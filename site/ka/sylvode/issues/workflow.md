---
title: სამუშაო პროცესის მდგომარეობები
description: Sylvode-ს issue-ები სამუშაო პროცესს მიჰყვებიან. გაეცანით ჩაშენებულ მდგომარეობებს, საკუთარ სამუშაო პროცესებს, მოქმედი სამუშაო პროცესის განსაზღვრის წესს და kanban-დაფას.
---

# სამუშაო პროცესის მდგომარეობები

Sylvode-ში ყოველ issue-ს აქვს **მდგომარეობა**, რომელიც მის ადგილს სამუშაო პროცესში აღნიშნავს. Kanban-დაფა თითოეული მდგომარეობისთვის ერთ სვეტს აჩვენებს.

Sylvode-ს მოყვება ოთხი მდგომარეობის ჩაშენებული სისტემური სამუშაო პროცესი და ის საკუთარ სამუშაო პროცესებსაც უჭერს მხარს. პროექტზე მოქმედი სამუშაო პროცესი -- მისი **მოქმედი სამუშაო პროცესი** -- განისაზღვრება ჯერ პროექტიდან, შემდეგ სამუშაო სივრციდან, შემდეგ კი სისტემის ნაგულისხმევიდან.

## ჩაშენებული მდგომარეობები

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> DN["Done"]
```

| მდგომარეობა | გასაღები | კატეგორია | საწყისი | საბოლოო |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `active` | დიახ | არა |
| Todo | `todo` | `active` | არა | არა |
| In Progress | `in_progress` | `active` | არა | არა |
| Done | `done` | `done` | არა | დიახ |

სისტემის ნაგულისხმევი სამუშაო პროცესის შეცვლა შეუძლებელია. მდგომარეობების შესაცვლელად შექმენით საკუთარი სამუშაო პროცესი. მისი `done` კატეგორია დაყენებულია იმ მიგრაციით, რომელიც მას ქმნის; თქვენ მიერ შექმნილი მდგომარეობები ირჩევენ [საკუთარ სამუშაო პროცესებში](#custom-workflows) ჩამოთვლილი კატეგორიებიდან.

## მდგომარეობის ცვლილებები

API ამოწმებს მხოლოდ იმას, რომ ახალი მდგომარეობა პროექტის მოქმედ სამუშაო პროცესს ეკუთვნის; ის არ ზღუდავს, რომელი მდგომარეობა რომელს შეიძლება მოჰყვეს. ნებისმიერი მდგომარეობის დაყენება ნებისმიერი სხვიდან შეიძლება.

თუ გაიგზავნება მდგომარეობა, რომელიც მოქმედ სამუშაო პროცესს არ ეკუთვნის, მოთხოვნა უარყოფილია შეცდომის კონვერტით, რომლის `code` არის `400`, შეტყობინებაში კი ჩამოთვლილია დაშვებული მდგომარეობები (`state must be one of: ...`).

## საკუთარი სამუშაო პროცესები {#custom-workflows}

პროექტის მოქმედი სამუშაო პროცესი შემდეგი თანმიმდევრობით განისაზღვრება:

```
Project workflow  >  Workspace workflow  >  System default
```

სამუშაო პროცესები სამუშაო სივრცის დონეზე იქმნება და პროექტებს ენიჭება; REST API-ს არ აქვს endpoint, რომელიც სამუშაო პროცესს მთელ სამუშაო სივრცეს მიანიჭებს. საკუთარი სამუშაო პროცესები ინახება `workflows` და `workflow_states` ცხრილებში (მიგრაცია `0024_workflow_config.sql`).

თითოეულ მდგომარეობას აქვს შემდეგი თვისებები:

| ველი | ტიპი | აღწერა |
|-------|------|-------------|
| `key` | string | მანქანისთვის წასაკითხი იდენტიფიკატორი (მაგალითად `in_review`), უნიკალური სამუშაო პროცესის ფარგლებში |
| `display_name` | string | ადამიანისთვის წასაკითხი სახელი (მაგალითად "In Review") |
| `category` | string | `unstarted`, `active`, `completed` ან `cancelled` (ნაგულისხმევად `active`) |
| `position` | integer | ჩვენების თანმიმდევრობა, უნიკალური სამუშაო პროცესის ფარგლებში |
| `color` | string | მდგომარეობის ნიშნის ფერი |
| `is_initial` | boolean | არის თუ არა ეს ახალი issue-ების ნაგულისხმევი მდგომარეობა |
| `is_terminal` | boolean | აღნიშნავს თუ არა ეს მდგომარეობა დასრულებას |

### საკუთარი სამუშაო პროცესის შექმნა API-ით

**ნაბიჯი 1 -- სამუშაო პროცესის შექმნა სამუშაო სივრცეში:**

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/workflows \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Engineering Flow",
    "description": "Adds review and QA states"
  }'
```

**ნაბიჯი 2 -- მდგომარეობების დამატება სამუშაო პროცესში:**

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

**ნაბიჯი 3 -- სამუშაო პროცესის მინიჭება პროექტისთვის:**

```bash
curl -X PUT http://localhost:8081/api/v1/projects/<project_id>/workflow \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"workflow_id": "<workflow_id>"}'
```

`"workflow_id": null`-ის გაგზავნა შლის პროექტის საკუთარ სამუშაო პროცესს, ასე რომ კვლავ სამუშაო სივრცის ან სისტემის სამუშაო პროცესი მოქმედებს.

### სამუშაო პროცესის endpoint-ები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/workflows` | სამუშაო პროცესის შექმნა (`name`, არასავალდებულო `description`) |
| GET | `/api/v1/workspaces/{workspace_id}/workflows` | სამუშაო პროცესების ჩამოთვლა |
| GET / PUT / DELETE | `/api/v1/workflows/{workflow_id}` | სამუშაო პროცესის წაკითხვა, განახლება ან წაშლა |
| GET / POST | `/api/v1/workflows/{workflow_id}/states` | მდგომარეობების ჩამოთვლა ან დამატება |
| PUT | `/api/v1/workflows/{workflow_id}/states/reorder` | მდგომარეობების გადალაგება (`state_ids`) |
| PUT / DELETE | `/api/v1/workflow-states/{state_id}` | მდგომარეობის განახლება ან წაშლა |
| PUT | `/api/v1/projects/{project_id}/workflow` | სამუშაო პროცესის მინიჭება პროექტისთვის (`workflow_id`) |
| GET | `/api/v1/projects/{project_id}/workflow/effective` | პროექტის მოქმედი სამუშაო პროცესის წაკითხვა |

ვებ-ინტერფეისი სამუშაო პროცესებს მართავს განყოფილებაში **Workspace → Workflows**.

### მაგალითი: 6-მდგომარეობიანი საინჟინრო სამუშაო პროცესი

```mermaid
graph LR
    BL["Backlog"] --> TD["Todo"]
    TD --> IP["In Progress"]
    IP --> IR["In Review"]
    IR --> QA["QA"]
    QA --> DN["Done"]
```

| მდგომარეობა | გასაღები | კატეგორია | საწყისი | საბოლოო |
|-------|-----|----------|---------|----------|
| Backlog | `backlog` | `unstarted` | დიახ | არა |
| Todo | `todo` | `unstarted` | არა | არა |
| In Progress | `in_progress` | `active` | არა | არა |
| In Review | `in_review` | `active` | არა | არა |
| QA | `qa` | `active` | არა | არა |
| Done | `done` | `completed` | არა | დიახ |

## Kanban-დაფა

პროექტის **Board** ხედი issue-ებს ბარათებად აჩვენებს, თითო სვეტი მოქმედი სამუშაო პროცესის თითო მდგომარეობისთვის, მდგომარეობების თანმიმდევრობით. `GET /api/v1/projects/{project_id}/board` დაფის მონაცემებს აბრუნებს.

## მდგომარეობის განახლება API-ით

```bash
# Move an issue to "in_progress"
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"state": "in_progress"}'
```

## მდგომარეობის განახლება MCP-ით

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

## პრიორიტეტის დონეები

| პრიორიტეტი | მნიშვნელობა |
|----------|-------|
| დაბალი | `low` |
| საშუალო | `medium` (ნაგულისხმევი) |
| მაღალი | `high` |
| სასწრაფო | `urgent` |

## შემდეგი ნაბიჯები

- [Sprint-ების დაგეგმვა](./sprints) -- Issue-ების დალაგება sprint-ებად
- [ეტიკეტები](./labels) -- Issue-ების კატეგორიზაცია
- [Issue-ების მიმოხილვა](./index) -- Issue-ის ველები
