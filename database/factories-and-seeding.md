---
title: Factories & Seeding
description: Typed test/seed factories and sequential seeders without global DB state.
---

# Factories & Seeding

## Typed Factories (`database/factory`)

```go
userFactory := factory.Define(func() models.User {
	n := factory.Sequence()
	return models.User{
		Name:  factory.Name(),
		Email: fmt.Sprintf("user%d@example.com", n),
	}
})

// In-memory instances
u := userFactory.Make()
users := userFactory.Count(5).MakeMany()

// Persist via an explicit callback
created, err := userFactory.Create(ctx, func(ctx context.Context, u models.User) (models.User, error) {
	return queries.CreateUser(ctx, ...)
})
```

## Seeders (`database/seed`)

```go
err := seed.Run(ctx, seed.SeederFunc(func(ctx context.Context) error {
	_, err := db.Exec(ctx, `INSERT INTO users ...`)
	return err
}))
```
