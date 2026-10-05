---
title: პროექტების მართვა
description: პროექტები სამუშაო სივრცის შიგნით აწესრიგებენ issue-ებს, sprint-ებს, ფორმებსა და მმართველობას. გაიგეთ, როგორ შექმნათ და მართოთ პროექტები Sylvode-ში.
---

# პროექტების მართვა

**პროექტი** სამუშაო სივრცის შიგნით არსებობს და შეიცავს issue-ებს, sprint-ებს, ფორმებს, რესურსებსა და მმართველობით წინადადებებს. თითოეულ პროექტს აქვს **გასაღები** (მაგალითად `API`, `FRONT`, `OPS2`), რომელიც მისი issue-ების იდენტიფიკატორების პრეფიქსია.

## პროექტის შექმნა

თქვენს სამუშაო სივრცეში გახსენით **Projects** და შექმენით პროექტი:

| ველი | სავალდებულო | აღწერა | მაგალითი |
|-------|----------|-------------|---------|
| სახელი | დიახ | საჩვენებელი სახელი | "Backend API" |
| გასაღები | დიახ | მხოლოდ დიდი ლათინური ასოები და ციფრები | "API" |
| პროექტის ტიპი | არა | სცენარის ტიპი, მაგალითად `code_project` | `code_project` |
| აღწერა | არა | პროექტის მოკლე აღწერა | "REST API and business logic" |

Issue-ის იდენტიფიკატორები აერთიანებს გასაღებს პროექტის შიგნით მიმდევრობით ნომერთან: `API-1`, `API-2` და ა.შ.

პროექტის შექმნა სცენარის შაბლონიდანაც შეიძლება (`scenario_template_key`), რომელიც აყენებს თავის სამუშაო პროცესს, ფორმებსა და რესურსებს; მათ ჩამოთვლის `GET /api/v1/scenario-templates`.

## პროექტის ხედები

ვებ-ინტერფეისი თითოეული პროექტისთვის შემდეგ ხედებს გთავაზობთ:

- **Issues** -- სიის ხედი ფილტრებითა და ძიებით.
- **Board** -- kanban ხედი, თითო სვეტი სამუშაო პროცესის თითო მდგომარეობისთვის.
- **Cycles** -- sprint-ების დაგეგმვა. იხილეთ [Sprint-ები](../issues/sprints).
- **Forms** -- უნივერსალური ბიზნეს-ფორმები და მათი ჩანაწერები.

## API ცნობარი

```bash
# List projects in a workspace
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects

# Create a project
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/projects \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"name": "Backend API", "key": "API"}'

# Get a project
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/projects/<project_id>
```

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/projects` | პროექტის შექმნა (`key`, `name`; არასავალდებულო `description`, `type_key`, `type_settings`, `scenario_template_key`) |
| GET | `/api/v1/workspaces/{workspace_id}/projects` | პროექტების ჩამოთვლა |
| GET | `/api/v1/projects/{id}` | პროექტის მიღება |
| PUT | `/api/v1/projects/{id}` | პროექტის განახლება |
| DELETE | `/api/v1/projects/{id}` | პროექტის წაშლა |
| GET | `/api/v1/export/project/{id}` | პროექტის ექსპორტი |
| POST | `/api/v1/workspaces/{workspace_id}/import/project` | პროექტის იმპორტი |

## MCP ინსტრუმენტები

| ინსტრუმენტი | სავალდებულო პარამეტრები | აღწერა |
|------|---------------------|-------------|
| `projects.list` | -- | ბოტის სამუშაო სივრცის პროექტების ჩამოთვლა |
| `projects.get` | `project_id` | პროექტის დეტალების მიღება |
| `projects.create` | `key`, `name` | პროექტის შექმნა |
| `projects.update` | `project_id` | სახელის, გასაღების, აღწერის ან ტიპის განახლება |
| `projects.delete` | `project_id` | პროექტის წაშლა |

CLI `sylvode` გთავაზობთ `projects list`-ს, `projects get <ID>`-სა და `projects create --key <KEY> --name <NAME>`-ს; იხილეთ [CLI](../cli/).

## შემდეგი ნაბიჯები

- [Issue-ები](../issues/) -- Issue-ების შექმნა და მართვა პროექტებში
- [წევრები](./members) -- სამუშაო სივრცის როლები
