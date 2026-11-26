---
title: Responses, API Resources & OpenAPI
description: Return JSON, HTML, redirects, SSE streams, fluent JsonResources, and auto-generated OpenAPI 3.1 docs.
---

# Responses, API Resources & OpenAPI

## Response Helpers (`http/ctx/`)

```go
return c.Status(201).JSON(post)
return c.Text("ok")
return c.HTML(htmlBytes)
return c.NoContent()
return ctx.NotFound("post not found")
return ctx.Unauthorized("invalid credentials")
return ctx.Forbidden("not allowed")
```

## API Resources (`http/resource/`)

Shape JSON responses cleanly without exposing internal fields (like `PasswordHash`):

```go
type UserResource struct {
    ID    int64   `json:"id"`
    Name  string  `json:"name"`
    Badge *string `json:"badge,omitempty"`
}

func toUserResource(u models.User) UserResource {
    return UserResource{
        ID:    u.ID,
        Name:  u.Name,
        Badge: resource.When(u.IsAdmin, "admin"),
    }
}

// Single item: {"data": {...}}
item := resource.Make(user, toUserResource)

// Collection: {"data": [...]}
list := resource.Collection(users, toUserResource)

// Paginated: {"data": [...], "meta": {"total":..., "current_page":...}}
paged := resource.FromPage(page, toUserResource)
```

## Automatic OpenAPI 3.1 (`http/openapi/`)

Enable in `bootstrap/app.go` with `rapide.WithOpenAPI("My API", "1.0.0")`. Every `GetTyped` / `PostTyped` / `PutTyped` / `PatchTyped` / `DeleteTyped` route automatically publishes its request/response JSON schemas at `/docs`.

## TypeScript & Typed Route Codegen (`http/typegen/`)

Generate strongly-typed frontend bindings (`types.ts`, `routes.ts`, and `live.ts`) directly from your Go routes and request/response structs:

```go
// Auto-regenerate on dev boot in bootstrap/app.go:
rapide.WithTypeGen() // defaults to resources/js/rapide
```

Or generate manually via the Artisan CLI:

```bash
go run. gen:ts
```

Use the generated typed helpers in TypeScript/Svelte/React/Vue:

```ts
import { routes } from './rapide/routes';

const url = routes['blog.show'].url({ slug: 'hello-world' });
const user = await routes['users.store'].call({ name: 'Ada', email: 'ada@example.com' });
```

Generated `call(...)` helpers send `credentials: 'same-origin'` and automatically forward `X-CSRF-TOKEN` when `<meta name="csrf-token">` is present.
