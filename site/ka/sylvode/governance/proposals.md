---
title: წინადადებები
description: მმართველობითი წინადადებების შექმნა, განხილვა, წარდგენა და მათზე ხმის მიცემა Sylvode-ში. წინადადებების ტიპები, ციკლის შაბლონები, შაბლონები, კომენტარები და დაკავშირებული issue-ები.
---

# წინადადებები

წინადადებები Sylvode-ში მმართველობითი გადაწყვეტილებების შესასვლელი წერტილია. წინადადება აღწერს ცვლილებას ან გადაწყვეტილებას, რომელიც გუნდის მონაწილეობას საჭიროებს, და გადის ფიქსირებულ სასიცოცხლო ციკლს -- draft-იდან ხმის მიცემის გავლით გადაწყვეტილებამდე.

## წინადადების სასიცოცხლო ციკლი

```mermaid
graph LR
    DRAFT["draft"] -->|submit| OPEN["open"]
    OPEN -->|start-voting or discussion window ends| VOTING["voting"]
    VOTING -->|voting window ends| APPROVED["approved"]
    VOTING -->|voting window ends| REJECTED["rejected"]
    OPEN -->|veto| VETOED["vetoed"]
    VOTING -->|veto| VETOED
```

| სტატუსი | როგორ ხვდება წინადადება ამ სტატუსში |
|--------|---------------------------|
| `draft` | შექმნილია. რედაქტირება მხოლოდ draft-ების შეიძლება. |
| `open` | ავტორი მას წარადგენს (`POST /proposals/{id}/submit`). იწყება განხილვის პერიოდი. |
| `voting` | ავტორი იწყებს ხმის მიცემას (`POST /proposals/{id}/start-voting`), ან worker მას გადაიყვანს, როცა განხილვის პერიოდი ამოიწურება. |
| `approved` / `rejected` | ხმის მიცემის პერიოდის ამოწურვის შემდეგ worker აჯამებს კენჭისყრას და იწერს გადაწყვეტილებას. |
| `vetoed` | წინადადების ერთ-ერთი სფეროს ვეტოს უფლების მქონე მას ვეტოს ადებს, სანამ ის `open` ან `voting` მდგომარეობაშია. |
| `archived` | ავტორი ან ადმინისტრატორი მას აარქივებს (`POST /proposals/{id}/archive`). |

### ციკლის შაბლონები {#cycle-templates}

ციკლის შაბლონი განსაზღვრავს განხილვისა და ხმის მიცემის პერიოდებს:

| `cycle_template` | განხილვა | ხმის მიცემა |
|------------------|-----------:|-------:|
| `rapid` | 1 საათი | 1 საათი |
| `fast` | 24 საათი | 24 საათი |
| `standard` | 72 საათი | 48 საათი |
| `critical` | 168 საათი | 72 საათი |

თუ ის მითითებული არ არის, ნაგულისხმევი მნიშვნელობა წინადადების ტიპზეა დამოკიდებული: `standard` -- `architecture`-სა და `resource`-ისთვის, `critical` -- `governance`-ისთვის, `rapid` -- დანარჩენებისთვის.

## წინადადების შექმნა

### ვებ-ინტერფეისით

გახსენით **Proposals** და შექმენით ახალი წინადადება სათაურით, ტიპით, შიგთავსითა და სფეროებით.

### API-ით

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

| ველი | სავალდებულო | მნიშვნელობები |
|-------|----------|--------|
| `title` | დიახ | -- |
| `proposal_type` | დიახ | `feature`, `architecture`, `priority`, `resource`, `governance`, `bugfix` |
| `content` | დიახ | წინადადების ტექსტი |
| `domains` | დიახ | სულ მცირე ერთი გადაწყვეტილების სფერო |
| `voting_rule` | არა | `simple_majority` (ნაგულისხმევი), `absolute_majority`, `consensus` |
| `cycle_template` | არა | `rapid`, `fast`, `standard`, `critical` |
| `template_id` | არა | წინადადების შაბლონი, რომლიდანაც ველები შეივსება |
| `workspace_id` | არა | საჭიროა მხოლოდ მაშინ, როცა მისი დადგენა შეუძლებელია შაბლონიდან ან ავტორის ერთადერთი სამუშაო სივრციდან |

### MCP-ით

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

## წინადადებების შაბლონები

შაბლონები წინადადებებს პროექტის დონეზე ასტანდარტებს. შაბლონს აქვს `name`, არასავალდებულო `description` და `template_type`, JSON `content` და ალმები `is_default` / `is_active`. ისინი იმართება `/api/v1/proposal-templates`-ის ქვეშ და **Proposal templates** გვერდზე. არააქტიური შაბლონით წინადადების შექმნა შეუძლებელია.

## წინადადებების დაკავშირება issue-ებთან

`POST /api/v1/proposals/{id}/issues` `issue_id`-ით issue-ს წინადადებასთან აკავშირებს; `GET` ჩამოთვლის დაკავშირებულ issue-ებს, ხოლო `DELETE /api/v1/proposals/{proposal_id}/issues/{issue_id}` კავშირს შლის. კავშირები ინახება `proposal_issue_links`-ში.

## წინადადების კომენტარები

თითოეულ წინადადებას აქვს საკუთარი განხილვის თემა, issue-ის კომენტარებისგან განცალკევებული. კომენტარს აქვს `content` და `comment_type`: `support`, `concern`, `objection`, `amendment` ან `general`.

```bash
curl -X POST http://localhost:8081/api/v1/proposals/<proposal_id>/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"comment_type": "concern", "content": "What about the build time?"}'
```

## MCP ინსტრუმენტები

| ინსტრუმენტი | სავალდებულო პარამეტრები | აღწერა |
|------|---------------------|-------------|
| `proposals.list` | `project_id` | წინადადებების ჩამოთვლა; არასავალდებულო ფილტრები `status`, `proposal_type`, `domain` |
| `proposals.get` | `proposal_id` | წინადადების დეტალების მიღება |
| `proposals.create` | `title`, `content`, `project_id` | წინადადების შექმნა draft მდგომარეობაში |
| `proposals.create_from_result` | `check_result_id` | წინადადების შექმნა შემოწმების შედეგიდან |

## შემდეგი ნაბიჯები

- [ხმის მიცემა და გადაწყვეტილებები](./voting) -- როგორ ითვლება ხმები და იწერება გადაწყვეტილებები
- [ნდობის ქულები](./trust-scores) -- როგორ განსაზღვრავს ნდობის ქულები ხმის წონებს
- [მმართველობის მიმოხილვა](./index) -- მმართველობის ყველა მოდული
