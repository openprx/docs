---
title: ავთენტიფიკაცია
description: Sylvode მომხმარებლებისთვის იყენებს JWT access და refresh ტოკენებს, ხოლო AI ასისტენტებისთვის, MCP სერვერისა და CLI-ისთვის -- სამუშაო სივრცის ბოტ-ტოკენებს. რეგისტრაცია, შესვლა, განახლება, გასვლა და ბოტ-ტოკენები.
---

# ავთენტიფიკაცია

Sylvode მომხმარებლებისთვის იყენებს **JWT access და refresh ტოკენებს**, ხოლო AI ასისტენტებისთვის, MCP სერვერისთვის, CLI `sylvode`-სა და სხვა ავტომატიზაციისთვის -- **ბოტ-ტოკენებს**.

## მომხმარებლის ავთენტიფიკაცია (JWT)

### რეგისტრაცია

`POST /api/v1/auth/register` იღებს `email`-ს, `name`-სა და `password`-ს (სულ მცირე 8 სიმბოლო):

```bash
curl -X POST http://localhost:8081/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "name": "Jane Doe",
    "password": "SecurePassword123"
  }'
```

პასუხი:

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "name": "Jane Doe",
      "role": "admin"
    },
    "tokens": {
      "access_token": "eyJ...",
      "refresh_token": "eyJ...",
      "token_type": "Bearer",
      "access_expires_in": 1296000,
      "refresh_expires_in": 1728000
    }
  }
}
```

პასუხი access და refresh ტოკენებს cookie-ებადაც აყენებს.

::: tip ვის შეუძლია რეგისტრაცია
სანამ მონაცემთა ბაზაში მომხმარებლები არ არის, რეგისტრაცია ღიაა და ახალი ანგარიში სისტემურ როლს `admin` იღებს. ამის შემდეგ მოთხოვნა სისტემის ადმინისტრატორის access ტოკენს უნდა შეიცავდეს, ახალი ანგარიში კი როლს `user` იღებს. ვებ-ინტერფეისს რეგისტრაციის გვერდი არ აქვს; ანგარიშებს ადმინისტრატორები ქმნიან განყოფილებაში **Admin → Users**.
:::

### შესვლა

```bash
curl -X POST http://localhost:8081/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePassword123"
  }'
```

პასუხს იგივე ფორმა აქვს, რაც რეგისტრაციის პასუხს: `user` თავისი `role`-ით და `tokens`. ბოტ-მომხმარებლებს შესვლა არ შეუძლიათ.

### Access ტოკენის გამოყენება

გაგზავნეთ access ტოკენი `Authorization` header-ში:

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/workspaces
```

### ტოკენის განახლება

როცა access ტოკენის ვადა ამოიწურება, ახალი წყვილის მისაღებად გამოიყენეთ refresh ტოკენი. Refresh ტოკენის გაგზავნა შესაძლებელია მოთხოვნის შიგთავსში ან, ბრაუზერიდან, `refresh_token` cookie-ის სახით:

```bash
curl -X POST http://localhost:8081/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "eyJ..."}'
```

### მიმდინარე მომხმარებელი

```bash
curl -H "Authorization: Bearer eyJ..." \
  http://localhost:8081/api/v1/auth/me
```

აბრუნებს მიმდინარე მომხმარებელს, `role`-ის ჩათვლით (`admin` ან `user`).

## ტოკენების კონფიგურაცია

ტოკენების ხელმოწერა და სიცოცხლის ხანგრძლივობა დგინდება კონფიგურაციის ფაილის `[auth]` სექციაში და არა გარემოს ცვლადებში:

| გასაღები | ნაგულისხმევი | აღწერა |
|-----|---------|-------------|
| `jwt_secret` | არ აქვს; **სავალდებულოა** | ხელს აწერს ყველა access და refresh ტოკენს. სულ მცირე 16 სიმბოლო; რეკომენდებულია 64 hex სიმბოლო |
| `access_ttl_seconds` | `1296000` (15 დღე) | Access ტოკენის სიცოცხლის ხანგრძლივობა |
| `refresh_ttl_seconds` | `1728000` (20 დღე) | Refresh ტოკენის სიცოცხლის ხანგრძლივობა |

```toml
[auth]
jwt_secret = "<output of openssl rand -hex 32>"
access_ttl_seconds = 86400
refresh_ttl_seconds = 1728000
```

::: danger საწარმოო უსაფრთხოება
`jwt_secret` დააგენერირეთ `openssl rand -hex 32`-ით და შეინახეთ საიდუმლოდ. მისი როტაცია ყველა გაცემულ ტოკენს აუქმებს. ჩანაცვლების ველების მნიშვნელობები გაშვებისას უარყოფილია.
:::

## ბოტ-ტოკენით ავთენტიფიკაცია

ბოტ-ტოკენები AI ასისტენტებსა და ავტომატიზებულ ინსტრუმენტებს აავთენტიფიცირებს. ისინი ერთ სამუშაო სივრცეს ეკუთვნის და `opr_` პრეფიქსს იყენებს.

### ბოტ-ტოკენების შექმნა

სამუშაო სივრცის owner-ები და admin-ები ბოტ-ტოკენებს ქმნიან ვებ-ინტერფეისში (**Workspace → Members**) ან API-ით:

```bash
curl -X POST http://localhost:8081/api/v1/workspaces/<workspace_id>/bots \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <access_token>" \
  -d '{"name": "Claude Assistant", "permissions": ["write"], "transport_surface": "rest"}'
```

პასუხი დაუმუშავებელ `token`-ს ერთხელ შეიცავს.

### ბოტ-ტოკენების გამოყენება

ბოტ-ტოკენები იგზავნება ისევე, როგორც access ტოკენები:

```bash
curl -H "Authorization: Bearer opr_abc123..." \
  http://localhost:8081/api/v1/workspaces/<workspace_id>/projects
```

### ბოტ-ტოკენის თვისებები

| თვისება | აღწერა |
|----------|-------------|
| პრეფიქსი | `opr_` |
| მასშტაბი | ერთი სამუშაო სივრცე |
| ნებართვები | `read` (უსაფრთხო HTTP მეთოდები; ნაგულისხმევი), `write` (ამატებს არაუსაფრთხო მეთოდებს), `admin` (ასევე ითვლება სამუშაო სივრცის ადმინისტრატორად) |
| სატრანსპორტო ზედაპირი | `rest` (ნაგულისხმევი), `mcp_http`, `mcp_sse`, `mcp_stdio`, `cli` ან `cli_tools_call`; ტოკენი ნებისმიერ სხვა ტრანსპორტზე უარყოფილია |
| ვადა | არასავალდებულო `expires_at` |
| იდენტობა | ქმნის ბოტ-მომხმარებელს; მოქმედებები ამ ბოტის სახელით აღირიცხება |

ვებ-ინტერფეისში შექმნილი ტოკენები `rest` ზედაპირს იყენებენ. MCP სერვერისა და CLI-ისთვის იხილეთ [ბოტ-ტოკენები](../workspace/members#bot-tokens).

## ავთენტიფიკაციის endpoint-ების შეჯამება

| Endpoint | მეთოდი | აღწერა |
|----------|--------|-------------|
| `/api/v1/auth/register` | POST | ანგარიშის შექმნა; ღიაა, სანამ არცერთი მომხმარებელი არ არსებობს, შემდეგ კი სისტემის ადმინისტრატორის ტოკენს მოითხოვს |
| `/api/v1/auth/login` | POST | შესვლა და ტოკენების მიღება |
| `/api/v1/auth/refresh` | POST | ტოკენების წყვილის განახლება |
| `/api/v1/auth/logout` | POST | გასვლა |
| `/api/v1/auth/me` | GET | მიმდინარე მომხმარებელი |
| `/api/v1/auth/me/profile` | PUT | სახელის, ელფოსტისა და ავატარის განახლება |
| `/api/v1/auth/me/password` | PUT | პაროლის შეცვლა |
| `/api/v1/auth/me/preferences` | GET, PUT | შეტყობინებების პარამეტრები |

## შემდეგი ნაბიჯები

- [endpoint-ების ცნობარი](./endpoints) -- endpoint-ების სია
- [MCP სერვერი](../mcp-server/) -- ბოტ-ტოკენები MCP-სთან
- [წევრები და ნებართვები](../workspace/members) -- როლები
