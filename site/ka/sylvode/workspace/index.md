---
title: სამუშაო სივრცის მართვა
description: სამუშაო სივრცე Sylvode-ს ორგანიზაციის უმაღლესი დონის ერთეულია. გაიგეთ, როგორ შექმნათ, მოამართოთ და მართოთ სამუშაო სივრცეები.
---

# სამუშაო სივრცის მართვა

**სამუშაო სივრცე** Sylvode-ს ორგანიზაციის უმაღლესი დონის ერთეულია. თითოეულ სამუშაო სივრცეს აქვს საკუთარი პროექტები, წევრები, ეტიკეტები, ბოტ-ტოკენები, webhook-ები და სამუშაო პროცესები, ხოლო მომხმარებლები შეიძლება რამდენიმე სამუშაო სივრცეს ეკუთვნოდნენ.

## სამუშაო სივრცის შექმნა

შესვლის შემდეგ გახსენით **Workspace** და შექმენით სამუშაო სივრცე შემდეგი ველებით:

| ველი | სავალდებულო | აღწერა |
|-------|----------|-------------|
| სახელი | დიახ | საჩვენებელი სახელი (მაგალითად "Engineering Team") |
| Slug | დიახ | URL-ისთვის მოსახერხებელი იდენტიფიკატორი; ვებ-ინტერფეისი მას სახელიდან აგენერირებს |

შემქმნელი მომხმარებელი სამუშაო სივრცის **owner** ხდება.

## სამუშაო სივრცის სტრუქტურა

```mermaid
graph TB
    WS["Workspace"]
    WS --> P1["Project A<br/>(key: PROJ)"]
    WS --> P2["Project B<br/>(key: API)"]
    WS --> M["Members<br/>owner · admin · member"]
    WS --> BOT["Bot tokens<br/>(opr_ prefix)"]
    WS --> WH["Webhooks"]
    WS --> WF["Workflows"]
    WS --> LB["Labels"]

    P1 --> I1["Issues"]
    P1 --> S1["Sprints"]
    P2 --> I2["Issues"]
    P2 --> S2["Sprints"]
```

ეტიკეტები სამუშაო სივრცის დონეზე იქმნება; იხილეთ [ეტიკეტები](../issues/labels).

## სამუშაო სივრცის გვერდები

ვებ-ინტერფეისი სამუშაო სივრცის ადმინისტრირებას შემდეგ გვერდებად აჯგუფებს:

- **Projects** -- სამუშაო სივრცის პროექტები. იხილეთ [პროექტები](./projects).
- **Members** -- არსებული მომხმარებლების დამატება, როლების შეცვლა, წევრების წაშლა და ბოტ-ტოკენების მართვა. იხილეთ [წევრები](./members).
- **Webhooks** -- გამავალი webhook endpoint-ები გარე ინტეგრაციებისთვის.
- **Workflows** -- სამუშაო პროცესის საკუთარი მდგომარეობები. იხილეთ [სამუშაო პროცესის მდგომარეობები](../issues/workflow).
- **Connections** -- სამუშაო სივრცის ბოტების ოპერაციების ჩანაწერები, რომლებიც მხოლოდ მეტამონაცემებს შეიცავს.
- **Flow** -- სამუშაო სივრცის Flow-ის გვერდები, ნავიგატორები და Collection-ები.
- **Settings** -- სამუშაო სივრცის გადარქმევა (slug ნაჩვენებია მხოლოდ წასაკითხად) ან მისი წაშლა.

## API-ით წვდომა

```bash
# List workspaces
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces

# Get workspace details
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>
```

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| POST | `/api/v1/workspaces` | სამუშაო სივრცის შექმნა (`slug`, `name`) |
| GET | `/api/v1/workspaces` | სამუშაო სივრცეების ჩამოთვლა |
| GET | `/api/v1/workspaces/{id}` | სამუშაო სივრცის მიღება |
| PUT | `/api/v1/workspaces/{id}` | `name`-ის ან `slug`-ის განახლება |
| DELETE | `/api/v1/workspaces/{id}` | სამუშაო სივრცის წაშლა |

## Webhook-ები {#webhooks}

სამუშაო სივრცის webhook-ები მოვლენებს HTTP endpoint-ზე აწვდიან, HMAC-SHA256-ით ხელმოწერილს `X-Webhook-Signature: sha256=<hex>`-ში. ისინი იმართება `/api/v1/workspaces/{workspace_id}/webhooks`-ის ქვეშ.

Webhook-ს შეუძლია გამოიწეროს ზუსტად ეს 14 მოვლენა; webhook-ის შექმნისას ან განახლებისას API ნებისმიერ სხვა მოვლენის სახელს უარყოფს:

| სფერო | მოვლენები |
|------|--------|
| Issue-ები | `issue.created`, `issue.updated`, `issue.assigned`, `issue.deleted`, `issue.state_changed` |
| კომენტარები | `comment.created`, `comment.updated`, `comment.deleted` |
| ეტიკეტები | `label.added`, `label.removed` |
| Sprint-ები | `sprint.started`, `sprint.completed` |
| AI ამოცანები | `ai.task_completed`, `ai.task_failed` |

ვებ-ინტერფეისის **Webhooks** გვერდი გთავაზობთ `issue.created`-ს, `issue.updated`-სა და `comment.created`-ს; დანარჩენების გამოსაწერად გამოიყენეთ API. თითოეული მიწოდება ერთხელ იგზავნება და აღირიცხება მისი მოთხოვნის header-ებით, პასუხის სტატუსითა და შიგთავსით; ავტომატური განმეორება არ ხდება. მიწოდების ჩანაწერები ჩამოთვლილია `/api/v1/workspaces/{workspace_id}/webhooks/{webhook_id}/deliveries`-ის ქვეშ.

ყოველი მიწოდება შეიცავს header-ებს `Content-Type: application/json`, `User-Agent: Sylvode-Webhook/1.0 (compatible; OpenPR-Webhook/1.0)`, `X-Webhook-Signature`, `X-Webhook-Event` და `X-Webhook-Delivery`. Endpoint-ები, რომლებიც კერძო ან შიდა მისამართებზე ამოიხსნება, უარყოფილია, თუ ისინი [`[outbound]`](../configuration/#outbound-requests)-ში არ არის ჩამოთვლილი. [Sylvode Webhook](/ka/sylvode-webhook/) არის მიმღები, რომელიც ამ მიწოდებებს აგენტებზე ანაწილებს.

## MCP-ით წვდომა

MCP სერვერი და CLI `sylvode` მოქმედებენ იმ სამუშაო სივრცის ფარგლებში, რომელიც კონფიგურაციის ფაილში `mcp.workspace_id`-ით არის მითითებული, ბოტ-ტოკენი კი მხოლოდ საკუთარ სამუშაო სივრცეში მუშაობს. MCP ინსტრუმენტები, როგორიცაა `projects.list`, ამ სამუშაო სივრცეზე მოქმედებენ; მისი არჩევა ცალკეული გამოძახებისთვის შეუძლებელია.

## შემდეგი ნაბიჯები

- [პროექტები](./projects) -- პროექტების შექმნა და მართვა სამუშაო სივრცეში
- [წევრები და ნებართვები](./members) -- წევრები, როლები და ბოტ-ტოკენები
