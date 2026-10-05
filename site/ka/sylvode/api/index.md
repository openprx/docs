---
title: REST API-ს მიმოხილვა
description: Sylvode გთავაზობთ REST API-ს /api/v1-ის ქვეშ სამუშაო სივრცეებისთვის, პროექტებისთვის, issue-ებისთვის, მმართველობისთვის, ფორმებისთვის, Flow-სთვის და სხვა. პასუხის კონვერტი, შეცდომის კოდები, გვერდებად დაყოფა და ჯანმრთელობის შემოწმებები.
---

# REST API-ს მიმოხილვა

Sylvode გთავაზობთ **Rust**-ითა და **Axum**-ით აგებულ REST API-ს. ყველა მარშრუტი მდებარეობს `/api/v1`-ის ქვეშ, დამატებით კი არსებობს ვერსიის გარეშე `/health` და `/ready`. მოთხოვნები და პასუხები JSON ფორმატშია, ხოლო მოთხოვნები ავთენტიფიცირდება JWT access ტოკენით ან სამუშაო სივრცის ბოტ-ტოკენით.

## საბაზო URL

```
http://localhost:8081/api/v1
```

`8081` არის API-ს პორტი, რომელსაც თანმხლები compose-ის სტეკი აქვეყნებს, და ამავე დროს API-ს საკუთარი ნაგულისხმევი მოსასმენი პორტი. Frontend-ის nginx `/api`-ს API-ზე გადაამისამართებს, ამიტომ frontend-ის უკან იგივე API ხელმისაწვდომია `http://localhost:3000/api/v1`-ზე; საწარმოო განთავსებები მას ჩვეულებრივ frontend-ის URL-ით აქვეყნებენ.

## პასუხის ფორმატი

პასუხები ერთ JSON კონვერტს იყენებენ.

### წარმატება

```json
{
  "code": 0,
  "message": "success",
  "data": { ... }
}
```

### შეცდომა

```json
{
  "code": 400,
  "message": "Detailed error description"
}
```

::: warning HTTP სტატუსი
შეცდომები კონვერტში აისახება. API-ს პასუხის HTTP სტატუსი არის `200` როგორც წარმატების, ისე შეცდომის შემთხვევაში, ამიტომ შეამოწმეთ `code` და არა HTTP სტატუსი.
:::

კონვერტის შეცდომის კოდები:

| კოდი | მნიშვნელობა |
|------|---------|
| 400 | არასწორი მოთხოვნა (ვალიდაციის შეცდომა) |
| 401 | არაავტორიზებული (ტოკენი აკლია ან არავალიდურია) |
| 403 | აკრძალული (არასაკმარისი ნებართვები) |
| 404 | ვერ მოიძებნა |
| 409 | კონფლიქტი (მაგალითად, უკვე დარეგისტრირებული ელფოსტა) |
| 500 | შიდა ან მონაცემთა ბაზის შეცდომა |

Flow და სხვა ახალი endpoint-ები შეცდომის კონვერტს ამატებენ სტაბილურ `error_code` სტრიქონს და, საჭიროების შემთხვევაში, `details` ობიექტს.

## API კატეგორიები

ყველა გზა `/api/v1`-ის მიმართ არის მოცემული:

| კატეგორია | გზები | აღწერა |
|----------|-------|-------------|
| [ავთენტიფიკაცია](./authentication) | `/auth/*` | რეგისტრაცია, შესვლა, განახლება, გასვლა, მიმდინარე მომხმარებელი |
| ადმინისტრირება | `/admin/*` | მომხმარებლების მართვა და სტატისტიკა (სისტემის ადმინისტრატორებისთვის) |
| სამუშაო სივრცეები და წევრები | `/workspaces`, `/workspaces/{id}/members`, `/workspaces/{id}/users` | სამუშაო სივრცეები, წევრები, მომხმარებლების ძიება |
| ბოტ-ტოკენები | `/workspaces/{id}/bots`, `/workspaces/{id}/bot-operation-logs` | ბოტ-ტოკენების მართვა და ოპერაციების ჩანაწერები |
| პროექტები | `/workspaces/{id}/projects`, `/projects/{id}` | პროექტების CRUD, რესურსები, კონტექსტი, დანამატები |
| Issue-ები | `/projects/{id}/issues`, `/issues/{id}`, `/issues/by-identifier/{identifier}` | Issue-ების CRUD, კომენტარები, ეტიკეტები, აქტივობები |
| დაფა | `/projects/{id}/board` | Kanban-დაფის მონაცემები |
| სამუშაო პროცესები | `/workspaces/{id}/workflows`, `/workflows/*`, `/workflow-states/*` | საკუთარი სამუშაო პროცესები |
| Sprint-ები | `/projects/{id}/sprints`, `/sprints/{id}` | Sprint-ების CRUD |
| ეტიკეტები | `/workspaces/{id}/labels`, `/labels/{id}` | ეტიკეტების CRUD |
| ძიება | `/search` | ქვესტრიქონის ძიება issue-ებში, პროექტებსა და კომენტარებში |
| მმართველობა | `/proposals/*`, `/decisions/*`, `/governance/*`, `/trust-scores/*`, `/vetoers`, `/impact-reviews/*`, `/proposal-templates/*` | მმართველობის ცენტრი |
| AI | `/projects/{id}/ai-participants/*`, `/projects/{id}/ai/tasks`, `/ai/callbacks/*` | AI მონაწილეები, ამოცანები და callback-ები |
| ფორმები | `/forms/*`, `/form-records/*`, `/form-views/*`, `/form-attachments/*` | უნივერსალური ფორმები |
| Flow | `/workspaces/{id}/features/flow`, `/flow/*`, `/collab/*` | Flow-ის ობიექტები და თანამშრომლობა |
| ფაილები | `/upload`, `/uploads/*` | ფაილების ატვირთვა და ჩამოტვირთვა |
| Webhook-ები | `/workspaces/{id}/webhooks/*` | Webhook-ების CRUD და მიწოდების ჩანაწერები |
| შეტყობინებები | `/notifications/*` | აპლიკაციის შიდა შეტყობინებები |

ძირითადი მოდულების endpoint-ები იხილეთ [endpoint-ების ცნობარში](./endpoints).

## შიგთავსის ტიპი

`POST`, `PUT` და `PATCH` მოთხოვნები აგზავნიან `Content-Type: application/json`-ს, გარდა ფაილების ატვირთვისა, რომელიც `multipart/form-data`-ს იყენებს.

## გვერდებად დაყოფა

გვერდებად დაყოფილი ჩამონათვალის endpoint-ები იღებენ `page`-სა და `per_page`-ს:

```bash
curl "http://localhost:8081/api/v1/projects/<id>/issues?page=1&per_page=20" \
  -H "Authorization: Bearer <token>"
```

Issue-ებისთვის `per_page` ნაგულისხმევად 15-ია და შეზღუდულია 100-ით.

## ძიება

ძიების endpoint რეგისტრისადმი არამგრძნობიარე ქვესტრიქონის დამთხვევით პოულობს issue-ებს, პროექტებსა და კომენტარებს:

```bash
curl "http://localhost:8081/api/v1/search?q=authentication" \
  -H "Authorization: Bearer <token>"
```

## ჯანმრთელობის შემოწმებები

ორ endpoint-ს ავთენტიფიკაცია არ სჭირდება:

```bash
# Liveness: {"code":0,"message":"success","data":{"status":"ok","service":"api"}}
curl http://localhost:8081/health

# Readiness: pings the database
curl http://localhost:8081/ready
```

## შემდეგი ნაბიჯები

- [ავთენტიფიკაცია](./authentication) -- JWT ავთენტიფიკაცია და ბოტ-ტოკენები
- [endpoint-ების ცნობარი](./endpoints) -- endpoint-ების სია
- [MCP სერვერი](../mcp-server/) -- AI-სთვის მოსახერხებელი ინტერფეისი 140 ინსტრუმენტით
