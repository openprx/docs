---
title: ეტიკეტები
description: დაალაგეთ და დააკატეგორიზეთ issue-ები ფერადი ეტიკეტებით Sylvode-ში. ეტიკეტები სამუშაო სივრცეს ეკუთვნის და მათი გამოყენება მისი ყველა პროექტის issue-ებზე შეიძლება.
---

# ეტიკეტები

ეტიკეტები issue-ების კატეგორიზაციისა და გაფილტვრისთვის გამოიყენება. თითოეულ ეტიკეტს აქვს სახელი, ფერი და არასავალდებულო აღწერა. ეტიკეტები **სამუშაო სივრცეს** ეკუთვნის: სამუშაო სივრცის ყველა პროექტს შეუძლია მათი გამოყენება, ხოლო პროექტის ეტიკეტების ჩამოთვლა მისი სამუშაო სივრცის ეტიკეტებს აბრუნებს.

## ეტიკეტების შექმნა

### API-ით

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/labels \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "name": "bug",
    "color": "#ef4444",
    "description": "Something is not working"
  }'
```

`name` სავალდებულოა; `color` და `description` არასავალდებულოა.

### MCP-ით

```json
{
  "method": "tools/call",
  "params": {
    "name": "labels.create",
    "arguments": {
      "name": "bug",
      "color": "#ef4444"
    }
  }
}
```

## ეტიკეტების სქემების მაგალითები

ეს მხოლოდ შემოთავაზებებია; Sylvode თქვენთვის არცერთ ეტიკეტს არ ქმნის.

### ტიპის მიხედვით

| ეტიკეტი | ფერი | აღწერა |
|-------|-------|-------------|
| `bug` | `#ef4444` (წითელი) | რაღაც გაფუჭებულია |
| `feature` | `#3b82f6` (ლურჯი) | ახალი ფუნქციის მოთხოვნა |
| `enhancement` | `#8b5cf6` (იისფერი) | არსებული ფუნქციის გაუმჯობესება |
| `documentation` | `#06b6d4` (ცისფერი) | დოკუმენტაციის განახლებები |
| `refactor` | `#f59e0b` (ქარვისფერი) | კოდის რეფაქტორინგი |

### პრიორიტეტის მიხედვით

| ეტიკეტი | ფერი | აღწერა |
|-------|-------|-------------|
| `P0-critical` | `#dc2626` (წითელი) | საწარმოო სისტემა გათიშულია |
| `P1-high` | `#ea580c` (ნარინჯისფერი) | მნიშვნელოვანი ფუნქცია გაფუჭებულია |
| `P2-medium` | `#eab308` (ყვითელი) | არაკრიტიკული პრობლემა |
| `P3-low` | `#22c55e` (მწვანე) | სასურველია, მაგრამ არა აუცილებელი |

## ეტიკეტების დამატება issue-ებზე

### API-ით

```bash
# Add one label to an issue
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/<label_id> \
  -H "Authorization: Bearer <token>"

# Add several labels at once
curl -X POST http://localhost:8081/api/v1/issues/<issue_id>/labels/batch \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"label_ids": ["<label_uuid>", "<label_uuid>"]}'
```

### MCP-ით

| ინსტრუმენტი | სავალდებულო პარამეტრები | აღწერა |
|------|---------------------|-------------|
| `work_items.add_label` | `work_item_id`, `label_id` | ერთი ეტიკეტის დამატება |
| `work_items.add_labels` | `work_item_id`, `label_ids` | რამდენიმე ეტიკეტის დამატება |
| `work_items.remove_label` | `work_item_id`, `label_id` | ეტიკეტის მოხსნა |
| `work_items.list_labels` | `work_item_id` | Issue-ის ეტიკეტების ჩამოთვლა |

## ეტიკეტების endpoint-ები

| მეთოდი | Endpoint | აღწერა |
|--------|----------|-------------|
| POST | `/api/v1/workspaces/{workspace_id}/labels` | ეტიკეტის შექმნა |
| GET | `/api/v1/workspaces/{workspace_id}/labels` | სამუშაო სივრცის ეტიკეტების ჩამოთვლა |
| GET | `/api/v1/projects/{project_id}/labels` | პროექტისთვის ხელმისაწვდომი ეტიკეტების ჩამოთვლა |
| PUT | `/api/v1/labels/{id}` | ეტიკეტის განახლება |
| DELETE | `/api/v1/labels/{id}` | ეტიკეტის წაშლა |
| GET | `/api/v1/issues/{issue_id}/labels` | Issue-ის ეტიკეტების ჩამოთვლა |
| POST | `/api/v1/issues/{issue_id}/labels/{label_id}` | ეტიკეტის დამატება issue-ზე |
| POST | `/api/v1/issues/{issue_id}/labels/batch` | რამდენიმე ეტიკეტის დამატება (`label_ids`) |
| DELETE | `/api/v1/issues/{issue_id}/labels/{label_id}` | ეტიკეტის მოხსნა issue-დან |

## ეტიკეტების მართვის MCP ინსტრუმენტები

| ინსტრუმენტი | სავალდებულო პარამეტრები | აღწერა |
|------|---------------------|-------------|
| `labels.list` | -- | სამუშაო სივრცის ეტიკეტების ჩამოთვლა |
| `labels.list_by_project` | `project_id` | პროექტისთვის ხელმისაწვდომი ეტიკეტების ჩამოთვლა |
| `labels.create` | `name` | ეტიკეტის შექმნა; `color` არასავალდებულოა |
| `labels.update` | `label_id` | სახელის, ფერის ან აღწერის განახლება |
| `labels.delete` | `label_id` | ეტიკეტის წაშლა |

CLI გთავაზობთ `sylvode labels list [--project <PROJECT>]`-ს.

## შემდეგი ნაბიჯები

- [Issue-ების მიმოხილვა](./index) -- Issue-ის ველები
- [სამუშაო პროცესის მდგომარეობები](./workflow) -- Issue-ის სასიცოცხლო ციკლი
- [Sprint-ების დაგეგმვა](./sprints) -- ეტიკეტიანი issue-ების დალაგება sprint-ებად
