---
title: Using sqlc
description: Optional compile-time verified SQL queries with sqlc and Rapide's DBTX-compatible *database.DB.
---

# Using `sqlc` (Optional)

Rapide’s `*database.DB` and `*database.Tx` implement `sqlc`’s `DBTX` interface directly (`ExecContext`, `PrepareContext`, `QueryContext`, `QueryRowContext`).

## Setup (`starter/sqlc.yaml`)

```yaml
version: "2"
sql:
  - engine: "sqlite"
    schema: "database/sql/schema.sql"
    queries: "database/sql/queries.sql"
    gen:
      go:
        package: "store"
        out: "app/store"
        emit_json_tags: true
        emit_empty_slices: true
        emit_interface: true
```

## Usage with `*database.DB`

Pass `db` directly to `store.New(db)` so `sqlc` queries reuse Rapide's connection pool and automatically trigger `QueryHook` (e.g. `/_watch` SQL telemetry):

```go
queries := store.New(db)

posts, err := queries.ListPublishedPosts(r.Context())
```

Inside a transaction:

```go
err := db.Tx(ctx, func(tx *database.Tx) error {
	qtx := queries.WithTx(tx.SQL())
	_, err := qtx.CreatePost(ctx, params)
	return err
})
```
