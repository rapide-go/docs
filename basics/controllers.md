---
title: Handlers
description: Idiomatic Go handler structs with explicit dependencies and standard net/http signatures.
---

# Handlers

Instead of empty controller singletons backed by a global container, Rapide handlers are plain Go structs holding their explicit dependencies (`*database.DB`, `*cache.Cache`, `mail.Mailer`, `*slog.Logger`).

## Handler Signature

Handlers use standard `net/http` types plus an `error` return:

```go
type HandlerFunc func(w http.ResponseWriter, r *http.Request) error
```

Returning an error invokes the router's `ErrorHandler` (by default `rapide.DefaultErrorHandler(logger)`, which maps `*rapide.HTTPError` via `errors.As` and logs 5xx errors).

## Example Handler Struct

```go
type Blog struct {
	DB    *database.DB
	Cache *cache.Cache
}

func (h *Blog) Show(w http.ResponseWriter, r *http.Request) error {
	ctx := r.Context()
	slug := rapide.Param(r, "slug")

	post, err := h.DB.One[models.Post](ctx,
		`SELECT * FROM posts WHERE slug = ? AND deleted_at IS NULL LIMIT 1`, slug,
	)
	if errors.Is(err, sql.ErrNoRows) {
		return rapide.ErrNotFound
	}
	if err != nil {
		return err
	}

	return rapide.JSON(w, http.StatusOK, post)
}
```
