---
title: Responses & Resources
description: JSON/HTML/Text response helpers, API resource transformers, OpenAPI 3.1, and TypeScript codegen.
---

# Responses & Resources

## Response Helpers

```go
return rapide.JSON(w, http.StatusOK, payload)
return rapide.Text(w, http.StatusOK, "pong")
return rapide.HTML(w, http.StatusOK, "<h1>Hello</h1>")
return rapide.NoContent(w)
return rapide.Redirect(w, r, "/dashboard")
```

## Structured Errors

```go
return rapide.ErrNotFound
return rapide.Abort(http.StatusForbidden, "cannot edit post")
return rapide.ValidationError(map[string]string{"email": "invalid"})
```

## API Resource Transformers (`http/resource`)

```go
dto := resource.Make(user, toUserDTO)
list := resource.Collection(users, toUserDTO)
page := resource.FromPage(users, resource.PageMeta{Total: 42, PerPage: 15, CurrentPage: 1, LastPage: 3}, toUserDTO)
```

## OpenAPI 3.1 & TypeScript Codegen

```go
openapi.Mount(r, "My API", "1.0.0")               // mounts /openapi.json and /docs
_ = typegen.Generate(r, "resources/js/rapide")   // emits types.ts and routes.ts
```
