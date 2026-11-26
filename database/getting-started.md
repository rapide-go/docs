---
title: Database Getting Started
description: Configure SQLite, PostgreSQL, or MySQL connections with zero boilerplate using config/database.go and query.Provider.
---

# Database: Getting Started

Rapide connects to **SQLite (pure-Go, zero CGO)**, **PostgreSQL**, or **MySQL** automatically from `config/database.go` and `.env`.

## Configuration (`.env`)

```env
DB_DRIVER=sqlite
DB_DSN=storage/database.sqlite
```

When `database/migrations/` self-registers via `rapide.RegisterMigrations(All()...)`, `rapide.New(...)` automatically boots `query.Provider` — creating SQLite parent directories, enabling WAL mode + foreign keys + busy timeout, selecting the matching SQL dialect, running pending migrations, and closing the DB cleanly on shutdown.

## Multiple Connections

```go
query.RegisterDB("analytics", func() (*sql.DB, error) {
    return sql.Open("postgres", os.Getenv("ANALYTICS_DSN"))
})

rows, err := query.QueryConnection[Metric]("analytics").Latest().Limit(100).Get()
```

## Transactions

```go
err := query.Transaction(ctx, func(tx *sql.Tx) error {
    _, err := query.QueryOn[models.Post](tx).Create(post)
    return err
})
```
