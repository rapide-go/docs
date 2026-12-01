---
title: Migrations
description: Explicit schema migrations with database/schema.Migrator.
---

# Migrations

Rapide’s `database/schema` provides a fluent, dialect-aware (`SQLite`, `Postgres`, `MySQL`) schema builder and `Migrator` without global `init()` registration.

## Defining a Migration

```go
func CreatePostsTable() schema.Migration {
	return schema.Migration{
		Name: "20260101000002_create_posts_table",
		Up: func(s *schema.Builder) error {
			return s.Create("posts", func(t *schema.Table) {
				t.ID()
				t.ForeignID("user_id")
				t.String("title")
				t.String("slug").Unique()
				t.Text("body")
				t.Boolean("published").Default("1")
				t.SoftDeletes()
				t.Timestamps()
			})
		},
		Down: func(s *schema.Builder) error {
			return s.Drop("posts")
		},
	}
}
```

## Running Migrations Explicitly

```go
ran, err := schema.NewMigrator(db.SQL(), migrations.All()...).Up(ctx)
```

For Postgres or MySQL, chain `.WithDialect(dialect.Postgres{})` or `.WithDialect(dialect.MySQL{})`.
