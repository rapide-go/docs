---
title: Cache
description: Context-first *cache.Cache with Go 1.27 generic methods and singleflight stampede protection.
---

# Cache

`rapide/cache` provides an instance-based `*cache.Cache` backed by `Memory` or `SQLStore`, with Go 1.27 generic methods and built-in `singleflight` coalescing.

## Setup

```go
appCache := cache.New(cache.NewMemory())
// or persistent SQLite/SQL cache:
sqlStore, err := cache.NewSQLStore(ctx, db.SQL())
appCache := cache.New(sqlStore)
```

## Usage

```go
posts, err := h.Cache.Remember[[]models.Post](ctx, "blog:posts", 30*time.Second, func(ctx context.Context) ([]models.Post, error) {
	return h.DB.All[models.Post](ctx, `SELECT * FROM posts`)
})

val, ok := h.Cache.Get[string](ctx, "greeting")
_ = h.Cache.Put(ctx, "greeting", "hello", time.Minute)
_ = h.Cache.Delete(ctx, "greeting")
_ = h.Cache.Flush(ctx)
```
