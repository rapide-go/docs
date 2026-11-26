---
title: Sanctum (Personal Access Tokens)
description: Issue revocable, SHA-256 hashed API tokens with fine-grained abilities and expiration.
---

# Personal Access Tokens (`auth/sanctum/`)

DB-backed, revocable bearer tokens (`id|secret`) where only the SHA-256 hash is stored in `personal_access_tokens`.

## Issuing Tokens

```go
mgr, err := sanctum.NewManager(query.DB(), query.DefaultDialect)

// Plaintext is returned once — show it to the user and never store it:
plain, tok, err := mgr.CreateToken(
    ctx,
    "42",
    "cli-deploy",
    []string{"posts:read", "posts:write"},
    30*24*time.Hour,
)
```

## Protecting API Routes & Checking Abilities

```go
api.Post("/posts", controllers.Blog.Store,
    sanctum.Middleware(mgr, loadUser),
    sanctum.RequireAbility("posts:write"),
)

// Inside a handler:
if sanctum.TokenCan(c, "posts:delete") {
    // ...
}
```

## Revoking Tokens

```go
_ = mgr.Revoke(ctx, tok.ID)      // single token
_ = mgr.RevokeAll(ctx, "42")     // all tokens for user 42
```
