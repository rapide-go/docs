---
title: Factories & Seeding
description: Generate realistic model test data with generic factories and zero external Faker dependencies.
---

# Factories & Seeding (`database/factory/`, `database/seed/`)

## Defining a Model Factory

```go
var UserFactory = factory.Define(func() models.User {
    return models.User{
        Name:  factory.Name(),
        Email: factory.Email(),
    }
})
```

## States, Counts & Persistence

```go
// Build in-memory structs without touching the DB:
draft := UserFactory.Make()
batch := UserFactory.Count(5).MakeMany()

// Apply state overrides and persist to the database:
admins, err := UserFactory.Count(3).State(func(u *models.User) {
    u.Role = "admin"
}).CreateMany()
```

## Built-In Fake Data Helpers

- `factory.Name()` — full name
- `factory.Email()` — guaranteed-unique email
- `factory.Slug(3)` — URL-friendly slug
- `factory.Sentence(8)` — capitalized sentence
- `factory.UUID()` — RFC 4122 v4 UUID
- `factory.IntRange(1, 100)` — cryptographic random int
- `factory.Sequence()` — monotonically increasing `int64`
