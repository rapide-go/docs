---
title: Generic Query Builder
description: Fluent, type-safe SQL queries, pagination, iter.Seq2 streaming cursors, and soft deletes.
---

# Generic Query Builder (`database/query/`)

## Basic Queries

```go
// Fetch by primary key (or automatic HTTP 404 via FindOrFail / FirstOrFail)
user, err := query.Query[models.User]().Find(42)
post, err := query.Query[models.Post]().FindOrFail(id)
post, err = query.Query[models.Post]().Where("slug", slug).FirstOrFail()
// FindOrFail / FirstOrFail wrap query.ErrNotFound in errs.NotFound (HTTP 404)

// Filter, sort & limit
posts, err := query.Query[models.Post]().
    Where("user_id", "=", user.ID).
    OrderBy("created_at", "DESC").
    Limit(20).
    Get()

// Count, Exists, FirstOrCreate
total, _ := query.Query[models.Post]().Count()
exists, _ := query.Query[models.User]().Where("email", email).Exists()
```

## Pagination

```go
page, err := query.Query[models.Post]().Latest().Paginate(1, 15)
// page.Data, page.Total, page.CurrentPage, page.LastPage
```

## Streaming Cursors (`iter.Seq2`)

Process millions of rows in constant memory using Go's `range` over iterators:

```go
for post, err := range query.Query[models.Post]().Cursor() {
    if err != nil {
        return err
    }
    exportRow(post)
}
```

## Soft Deletes & Dynamic Tables

```go
// Soft delete (sets deleted_at)
_, _ = query.Query[models.Post]().Where("id", "=", id).Delete()

// Include soft-deleted rows
all, _ := query.Query[models.Post]().WithTrashed().Get()

// Override table name safely (identifier-validated)
logs, _ := query.Query[AuditLog]().Table("audit_2026").Get()
```
