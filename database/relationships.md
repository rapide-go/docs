---
title: Relationships & Eager Loading
description: Define BelongsTo and HasMany relations and eliminate N+1 queries with batched generic eager loading.
---

# Relationships & Eager Loading (`database/relation/`)

## Lazy Relationships

```go
func (p Post) AuthorRel() *relation.BelongsTo[User] {
    return relation.BelongsToOf[User](p.UserID)
}

func (u User) PostsRel() *relation.HasMany[Post] {
    return relation.HasManyOf[Post]("user_id", u.ID)
}

// Usage:
author, err := post.AuthorRel().First()
posts, err := user.PostsRel().Get()
```

## N+1-Free Batched Eager Loading

Load parents, children, or child counts for an entire slice in **one** `WHERE ... IN (...)` query:

```go
posts, _ := query.Query[models.Post]().Latest().Limit(50).Get()

// 1 query for all authors instead of 50:
_ = relation.LoadBelongsTo(
    posts,
    func(p models.Post) int64 { return p.UserID },
    "id",
    func(u models.User) int64 { return u.ID },
    func(p *models.Post, u models.User) { p.Author = new(u) },
)

// HasMany eager load:
_ = relation.LoadHasMany(
    users,
    func(u models.User) int64 { return u.ID },
    "user_id",
    func(p models.Post) int64 { return p.UserID },
    func(u *models.User, ps []models.Post) { u.Posts = ps },
)

// WithCount equivalent:
_ = relation.CountHasMany(
    users,
    func(u models.User) int64 { return u.ID },
    "user_id",
    func(p models.Post) int64 { return p.UserID },
    func(u *models.User, n int) { u.PostsCount = n },
)
```
