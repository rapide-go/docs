---
title: Requests & Validation
description: Strict encoding/json/v2 request decoding, path/query helpers, and struct-tag or rule-based validation.
---

# Requests & Validation

## Path & Query Helpers

```go
slug := rapide.Param(r, "slug")
id, err := rapide.ParamInt64(r, "id")       // returns 400 HTTPError if invalid
page := rapide.QueryInt(r, "page", 1)
active := rapide.QueryBool(r, "active", false)
```

## Strict JSON Decoding (`encoding/json/v2`)

`rapide.DecodeJSON[T](r)` reads `r.Body` (capped at 1 MiB) using Go 1.27 `encoding/json/v2` with `json.RejectUnknownMembers(true)`:

```go
req, err := rapide.DecodeJSON[CreateUserRequest](r)
if err != nil {
	return err // 400 HTTPError
}
```

## Struct & Rule Validation

```go
type CreateUserRequest struct {
	Name  string `json:"name" validate:"required,min=2,max=80"`
	Email string `json:"email" validate:"required,email"`
}

if err := validation.Validate(&req); err != nil {
	if verrs, ok := err.(validation.Errors); ok {
		// Convert to 422 JSON or Inertia BackWithErrors
	}
}
```

Database rules (`validation.Unique(db.SQL(), "users", "email")`, `validation.Exists(db.SQL(), "users", "id")`) accept `*sql.DB` explicitly.
