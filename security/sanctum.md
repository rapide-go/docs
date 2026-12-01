---
title: Sanctum (API Tokens)
description: SQL-backed revocable personal access tokens with fine-grained abilities.
---

# Sanctum (Personal Access Tokens)

`auth/sanctum` provides revocable, hashed personal access tokens backed by `*sql.DB`.

## Setup

```go
tokens, err := sanctum.NewManager(db.SQL(), dialect.SQLite{})
if err != nil {
	return err
}
```

## Issuing & Verifying Tokens

```go
plainText, tok, err := tokens.CreateToken(ctx, "42", "cli-token", []string{"posts:write"}, 30*24*time.Hour)
```

## Middleware & Ability Checks

```go
authMW := sanctum.Middleware(tokens, func(ctx context.Context, userID string) (models.User, error) {
	return db.One[models.User](ctx, `SELECT id, name, email FROM users WHERE id = ? LIMIT 1`, userID)
})

r.Post("/api/posts", h.Store, authMW, sanctum.RequireAbility("posts:write"))
```

Inside a handler, inspect the token via `sanctum.TokenFromContext(r.Context())` or `sanctum.TokenCan(r.Context(), "posts:write")`.
