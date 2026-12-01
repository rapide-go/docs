---
title: Database Getting Started
description: Context-first *database.DB with Go 1.27 generic query methods, transactions, streaming, and query hooks.
---

# Database Getting Started

`rapide/database` is a zero-dependency, `context.Context`-first wrapper around `database/sql` using Go 1.27 generic receiver methods.

## Opening a Connection

```go
db, err := database.Open(ctx, cfg.DB,
	database.WithQueryHook(watch.QueryHook()),
)
if err != nil {
	return err
}
defer db.Close()
```

When `Driver` is `"sqlite"` or `"sqlite3"`, `Open` automatically enables `PRAGMA journal_mode=WAL`, `PRAGMA foreign_keys=ON`, and `PRAGMA busy_timeout=5000`.

## Querying with Go 1.27 Generic Methods

```go
// Scan all matching rows into []Post
posts, err := db.All[Post](ctx, `SELECT id, title, slug FROM posts WHERE deleted_at IS NULL`)

// Scan a single row (returns sql.ErrNoRows if missing)
post, err := db.One[Post](ctx, `SELECT id, title, slug FROM posts WHERE slug = ? LIMIT 1`, slug)

// Stream rows lazily using Go 1.23+ iter.Seq2
for post, err := range db.Iter[Post](ctx, `SELECT id, title FROM posts`) {
	if err != nil {
		return err
	}
	// process post
}

// Execute statements
res, err := db.Exec(ctx, `UPDATE posts SET published = ? WHERE id = ?`, true, id)
```

## Transactions

`db.Tx` rolls back automatically on any returned error or panic:

```go
err := db.Tx(ctx, func(tx *database.Tx) error {
	if _, err := tx.Exec(ctx, `INSERT INTO posts ...`, ...); err != nil {
		return err
	}
	_, err := tx.Exec(ctx, `UPDATE users SET post_count = post_count + 1 WHERE id = ?`, userID)
	return err
})
```
