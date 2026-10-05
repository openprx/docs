---
title: Sprint-ების მართვა
description: დაგეგმეთ და აღრიცხეთ სამუშაო დროში შეზღუდულ იტერაციებად Sylvode-ს sprint-ებით. შექმენით sprint-ები, მიანიჭეთ issue-ები და გადაიყვანეთ sprint-ები მათ სტატუსებს შორის.
---

# Sprint-ების მართვა

Sprint-ები დროში შეზღუდული იტერაციებია სამუშაოს ორგანიზებისა და აღრიცხვისთვის. თითოეული sprint ეკუთვნის პროექტს და აქვს სახელი, არასავალდებულო თარიღები და სტატუსი. ვებ-ინტერფეისში sprint-ები იმართება პროექტის **Cycles** ხედში.

## Sprint-ის შექმნა

### API-ით

```bash
curl -X POST http://localhost:8081/api/v1/projects/<project_id>/sprints \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "Sprint 1",
    "start_date": "2026-03-24",
    "end_date": "2026-04-07"
  }'
```

### MCP-ით

```json
{
  "method": "tools/call",
  "params": {
    "name": "sprints.create",
    "arguments": {
      "project_id": "<project_uuid>",
      "name": "Sprint 1",
      "start_date": "2026-03-24",
      "end_date": "2026-04-07"
    }
  }
}
```

## Sprint-ის ველები

| ველი | API სახელი | სავალდებულო | აღწერა |
|-------|----------|----------|-------------|
| სახელი | `name` | დიახ | Sprint-ის სახელი (მაგალითად "Sprint 1") |
| აღწერა | `description` | არა | Sprint-ის მიზანი ან შენიშვნები |
| დაწყების თარიღი | `start_date` | არა | Sprint-ის დაწყების თარიღი |
| დასრულების თარიღი | `end_date` | არა | Sprint-ის დასრულების თარიღი |
| სტატუსი | `status` | არა | `planned` (ნაგულისხმევი), `active`, `completed` ან `cancelled` |

სტატუსი ცხადად დგინდება sprint-ის შექმნისას ან განახლებისას. Sprint-ის სტატუსის `active`-ზე შეცვლა გამოსცემს webhook მოვლენას `sprint.started`, ხოლო `completed`-ზე შეცვლა -- `sprint.completed`-ს.

## Issue-ების მინიჭება sprint-ებისთვის

დააყენეთ issue-ის `sprint_id`:

```bash
curl -X PUT http://localhost:8081/api/v1/issues/<issue_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"sprint_id": "<sprint_uuid>"}'
```

MCP ინსტრუმენტები `work_items.create` და `work_items.update` ასევე იღებენ `sprint_id`-ს.

## Sprint-ის endpoint-ები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| POST | `/api/v1/projects/{project_id}/sprints` | Sprint-ის შექმნა |
| GET | `/api/v1/projects/{project_id}/sprints` | პროექტის sprint-ების ჩამოთვლა |
| PUT | `/api/v1/sprints/{id}` | Sprint-ის განახლება, მისი სტატუსის ჩათვლით |
| DELETE | `/api/v1/sprints/{id}` | Sprint-ის წაშლა |

## Sprint-ის დაგეგმვის სამუშაო პროცესი

ტიპური ციკლი:

1. **შექმენით sprint** დაწყებისა და დასრულების თარიღებით; ის იწყება როგორც `planned`.
2. **გადახედეთ backlog-ს** და დააყენეთ `sprint_id` იმ issue-ებზე, რომლებიც უნდა შევიდეს.
3. **დააყენეთ პრიორიტეტები და შემსრულებლები** sprint-ის issue-ებისთვის.
4. **დაიწყეთ sprint** მისი სტატუსის `active`-ზე დაყენებით.
5. **თვალი ადევნეთ პროგრესს** დაფაზე.
6. **დაასრულეთ sprint** მისი სტატუსის `completed`-ზე დაყენებით.

## MCP ინსტრუმენტები

| ინსტრუმენტი | სავალდებულო პარამეტრები | აღწერა |
|------|---------------------|-------------|
| `sprints.list` | `project_id` | პროექტის sprint-ების ჩამოთვლა |
| `sprints.create` | `project_id`, `name` | Sprint-ის შექმნა; არასავალდებულო `description`, `start_date`, `end_date`, `status` |
| `sprints.update` | `sprint_id` | სახელის, თარიღების ან სტატუსის განახლება |
| `sprints.delete` | `sprint_id` | Sprint-ის წაშლა |

CLI გთავაზობთ `sylvode sprints list --project <PROJECT>`-ს.

## შემდეგი ნაბიჯები

- [სამუშაო პროცესის მდგომარეობები](./workflow) -- Issue-ის მდგომარეობები
- [ეტიკეტები](./labels) -- Issue-ების კატეგორიზაცია
- [Issue-ების მიმოხილვა](./index) -- Issue-ის ველები
