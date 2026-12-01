---
title: Dependency Injection
description: Explicit, compile-time dependency injection in Rapide — zero global containers or init() magic.
---

# Dependency Injection

Rapide intentionally avoids runtime IoC containers, global facades, and `init()` side effects. Instead, dependencies are wired explicitly using standard Go structs and constructors.

## Why Explicit Wiring?

- **Compile-time safety**: Missing or mismatched dependencies fail at `go build`, never at runtime.
- **Zero hidden globals**: Every package is safe for `t.Parallel()` tests with isolated in-memory databases and caches.
- **Standard Go**: Any third-party library plugs in directly without adapter wrappers.

## Pattern: Handler Structs

```go
type Blog struct {
	DB    *database.DB
	Cache *cache.Cache
}

func (h *Blog) Index(w http.ResponseWriter, r *http.Request) error {
	ctx := r.Context()
	posts, err := h.Cache.Remember[[]models.Post](ctx, "blog:posts", 30*time.Second, func(ctx context.Context) ([]models.Post, error) {
		return h.DB.All[models.Post](ctx, `SELECT * FROM posts WHERE deleted_at IS NULL ORDER BY created_at DESC`)
	})
	if err != nil {
		return err
	}
	return inertia.Render(w, r, "Blog/Index", igo.Props{"posts": posts})
}
```

## Wiring in `bootstrap/app.go`

In `starter/bootstrap/app.go`, `NewApp(ctx, cfg)` constructs the logger, database, session store, cache, queue pool, and router, and passes them explicitly into `routes.Register(r, routes.Deps{...})`.
