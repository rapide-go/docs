---
title: Authentication
description: Context-based session, bearer token, JWT, API key, and email verification middleware.
---

# Authentication

Rapide’s `auth` package uses standard `func(http.Handler) http.Handler` middleware and stores the typed principal in `r.Context()`.

## Retrieving the Authenticated User

```go
user, ok := auth.FromContext[models.User](r.Context())
if !ok {
	return rapide.ErrUnauthorized
}
```

## Session Authentication (Web)

```go
webAuth := auth.SessionRedirect("/login", func(ctx context.Context, userID any) (models.User, error) {
	return db.One[models.User](ctx, `SELECT id, name, email FROM users WHERE id = ? LIMIT 1`, userID)
})

r.Get("/dashboard", dash.Index, webAuth)
```

In your login/logout handlers:

```go
if err := auth.Login(r.Context(), user.ID); err != nil {
	return err
}
auth.Logout(r.Context())
```

## Bearer, JWT & API Key Guards

- `auth.Bearer(func(ctx context.Context, token string) (User, error))`
- `auth.JWT[Claims](secret)`
- `auth.APIKey("X-API-Key", func(ctx context.Context, key string) (Principal, error))`
- `auth.Verified()` (requires user to implement `auth.Verifiable`)
