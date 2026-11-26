---
title: Models & Observers
description: Define ORM models with timestamps, soft deletes, BeforeCreate hooks, and global lifecycle observers.
---

# Models & Observers

## Defining a Model (`database/model/`)

Embed `model.Model` for `id`, `created_at`, `updated_at`, and optionally `model.SoftDeletes` for `deleted_at`:

```go
type Post struct {
    model.Model
    model.SoftDeletes
    UserID int64  `db:"user_id" json:"user_id"`
    Title  string `db:"title" json:"title"`
    Slug   string `db:"slug" json:"slug"`
    Body   string `db:"body" json:"body"`
    Author *User  `db:"-" json:"author,omitempty"`
}

func (Post) TableName() string { return "posts" }
```

## Model Observers (`database/query/observers.go`)

Hook into `Creating`, `Created`, `Updating`, `Updated`, `Deleting`, and `Deleted` in `app/providers/app_provider.go`:

```go
query.Observe(query.Observer[models.Post]{
    Creating: func(p *models.Post) error {
        if p.Slug == "" {
            p.Slug = str.Slug(p.Title)
        }
        return nil
    },
    Created: func(_ *models.Post) { cache.Forget("blog:posts:index") },
    Updated: func(_ int64)        { cache.Forget("blog:posts:index") },
    Deleted: func(_ int64)        { cache.Forget("blog:posts:index") },
})
```
