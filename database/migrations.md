---
title: Migrations & Schema Builder
description: Write dialect-aware reversible database migrations with Rapide Blueprint-style schema definitions.
---

# Migrations & Schema Builder (`database/schema/`)

Generate a timestamped migration:

```bash
rapide make:migration create_posts_table
```

## Writing a Migration

```go
func CreatePostsTable() schema.Migration {
    return schema.Migration{
        Name: "20260101000002_create_posts_table",
        Up: func(b *schema.Builder) error {
            return b.Create("posts", func(t *schema.Table) {
                t.ID()
                t.ForeignID("user_id")
                t.String("title")
                t.String("slug").Unique()
                t.Text("body")
                t.Timestamps()
            })
        },
        Down: func(b *schema.Builder) error {
            return b.Drop("posts")
        },
    }
}
```

## Running Migrations

```bash
go run. migrate
go run. migrate:status
go run. migrate:rollback
go run. migrate:fresh
```

All migrations registered in `database/migrations/registry.go` (`rapide.RegisterMigrations(All()...)`) also run automatically at app boot.
