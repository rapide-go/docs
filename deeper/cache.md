---
title: Cache
description: In-memory and SQL-backed cache stores with stampede-proof RememberCoalesced and clean facade helpers.
---

# Cache (`cache/`)

## Configuration (`.env`)

```env
CACHE_DRIVER=memory   # "memory" or "sql"
CACHE_TTL=5m
```

## Basic Usage

```go
cache.Put("settings:site", site, 10*time.Minute)

if site, ok := cache.Get[SiteSettings]("settings:site"); ok {
    // ...
}

cache.Forget("blog:posts:index")
cache.Flush()
```

## Remember & Stampede Protection

`RememberCoalesced` uses Go singleflight so hundreds of concurrent misses only query the database once:

```go
posts, err := cache.RememberCoalesced("blog:posts:index", 30*time.Second, func() ([]models.Post, error) {
    return query.Query[models.Post]().Latest().Get()
})
```

## Named Stores

```go
sqlCache := cache.UseStore("sql")
```
