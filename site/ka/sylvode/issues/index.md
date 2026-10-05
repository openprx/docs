---
title: Issue-ები და აღრიცხვა
description: Sylvode-ს issue-ები (სამუშაო ერთეულები) სამუშაოს ძირითადი ერთეულია. აღრიცხეთ ამოცანები, ხარვეზები და ფუნქციები მდგომარეობებით, პრიორიტეტებით, შემსრულებლებით, sprint-ებით, ეტიკეტებითა და კომენტარებით.
---

# Issue-ები და აღრიცხვა

Issue-ები, რომლებსაც სამუშაო ერთეულებსაც უწოდებენ, Sylvode-ში სამუშაოს ძირითადი ერთეულია. ისინი წარმოადგენენ ამოცანებს, ხარვეზებს, ფუნქციებს ან პროექტის ფარგლებში აღსარიცხი სამუშაოს ნებისმიერ სხვა ნაწილს.

## Issue-ის ველები

| ველი | API სახელი | სავალდებულო | აღწერა |
|-------|----------|----------|-------------|
| სათაური | `title` | დიახ | სამუშაოს მოკლე აღწერა |
| აღწერა | `description` | არა | უფრო ვრცელი აღწერა |
| მდგომარეობა | `state` | არა | პროექტის მოქმედი სამუშაო პროცესის მდგომარეობა (იხილეთ [სამუშაო პროცესი](./workflow)); ნაგულისხმევად პროექტის ნაგულისხმევი მდგომარეობა |
| პრიორიტეტი | `priority` | არა | `low`, `medium`, `high` ან `urgent`; ნაგულისხმევად `medium` |
| შემსრულებელი | `assignee_id` | არა | Issue-ზე პასუხისმგებელი მომხმარებელი, ადამიანი ან ბოტი |
| Sprint | `sprint_id` | არა | Sprint, რომელსაც issue ეკუთვნის |
| ვადა | `due_at` | არა | დასრულების სამიზნე თარიღი |
| ეტიკეტები | -- | არა | ემატება ეტიკეტების endpoint-ებით (იხილეთ [ეტიკეტები](./labels)) |

## Issue-ის იდენტიფიკატორები

თითოეულ issue-ს აქვს ადამიანისთვის წასაკითხი იდენტიფიკატორი, რომელიც შედგება პროექტის გასაღებისა და პროექტის შიგნით მიმდევრობითი ნომრისგან:

```
API-1, API-2, API-3, ...
FRONT-1, FRONT-2, ...
```

`GET /api/v1/issues/by-identifier/{identifier}` და MCP ინსტრუმენტი `work_items.get_by_identifier` issue-ს იდენტიფიკატორით პოულობენ.

## Issue-ების შექმნა

### ვებ-ინტერფეისით

1. გახსენით თქვენი პროექტის **Issues** ხედი.
2. შექმენით issue და შეავსეთ სათაური და არასავალდებულო ველები.
3. შეინახეთ.

### REST API-ით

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

### MCP-ით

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

### CLI-ით

```bash
sylvode work-items create --project <project_uuid> --title "Implement user settings page" --state todo
```

## კომენტარები

```bash
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"content": "Fixed in commit abc123. Ready for review."}'
```

კომენტარებს შეუძლიათ შეიცავდნენ `mentions`-ს (მომხმარებლების UUID-ები). ისინი ასევე ხელმისაწვდომია MCP ინსტრუმენტებით `comments.create`, `comments.list` და `comments.delete`, და `sylvode comments list|create`-ით.

## აქტივობის ლენტი

ცვლილებები აღირიცხება აქტივობის ლენტებში, რომლებიც იკითხება issue-ის, პროექტისა და სამუშაო სივრცის დონეზე:

| Endpoint | მასშტაბი |
|----------|-------|
| `GET /api/v1/issues/{issue_id}/activities` | ერთი issue |
| `GET /api/v1/projects/{project_id}/activities` | ერთი პროექტი |
| `GET /api/v1/workspaces/{workspace_id}/activities` | ერთი სამუშაო სივრცე |

## ფაილების ატვირთვა

`POST /api/v1/upload` იღებს `multipart/form-data`-ს `file` ველით, 50 MB-მდე:

```bash
curl -X POST http://localhost:8081/api/v1/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@screenshot.png"
```

ან MCP-ით, base64-ით დაკოდირებული შიგთავსით:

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

დაშვებული გაფართოებები: `png`, `jpg`, `jpeg`, `gif`, `webp`, `mp4`, `webm`, `mov`, `avi`, `zip`, `gz`, `tar.gz`, `log`, `txt`, `pdf`, `json`, `csv`, `xml`. MCP ინსტრუმენტები `work_items.create`, `work_items.update` და `comments.create` იღებენ `attachments` არგუმენტს.

## ძიება

`GET /api/v1/search` რეგისტრისადმი არამგრძნობიარე ქვესტრიქონის დამთხვევით პოულობს issue-ებს (სათაური და აღწერა), პროექტებს (სახელი, გასაღები და აღწერა) და კომენტარებს:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8081/api/v1/search?q=authentication&type=issue&limit=20"
```

`type` არის `issue`, `project` ან `comment` (გამოტოვებისას სამივე), ხოლო `limit` ნაგულისხმევად 50-ია, მაქსიმუმ 100. MCP ინსტრუმენტი `search.all` და `sylvode search <QUERY>` იმავე ძიებას იყენებენ; `work_items.search` ეძებს სამუშაო ერთეულებს ყველა იმ პროექტში, რომელზეც გამომძახებელს წვდომა აქვს.

## MCP ინსტრუმენტები

| ინსტრუმენტი | სავალდებულო პარამეტრები | აღწერა |
|------|---------------------|-------------|
| `work_items.list` | `project_id` | პროექტის issue-ების ჩამოთვლა, ფილტრებითა და გვერდებად დაყოფით |
| `work_items.get` | `work_item_id` | Issue-ის მიღება UUID-ით |
| `work_items.get_by_identifier` | `identifier` | Issue-ის მიღება იდენტიფიკატორით (მაგალითად `API-42`) |
| `work_items.create` | `project_id`, `title` | Issue-ის შექმნა |
| `work_items.update` | `work_item_id` | Issue-ის განახლება |
| `work_items.delete` | `work_item_id` | Issue-ის წაშლა |
| `work_items.search` | `query` | Issue-ების ძიება |
| `comments.create` | `work_item_id`, `content` | კომენტარის დამატება |
| `comments.list` | `work_item_id` | კომენტარების ჩამოთვლა |
| `comments.delete` | `comment_id` | კომენტარის წაშლა |
| `files.upload` | `filename`, `content_base64` | ფაილის ატვირთვა |

## შემდეგი ნაბიჯები

- [სამუშაო პროცესის მდგომარეობები](./workflow) -- Issue-ის სასიცოცხლო ციკლი
- [Sprint-ების დაგეგმვა](./sprints) -- Issue-ების დალაგება sprint-ებად
- [ეტიკეტები](./labels) -- Issue-ების კატეგორიზაცია
