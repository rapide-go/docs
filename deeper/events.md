---
title: Events & Listeners
description: Type-safe generic event dispatching and listeners with zero string event names.
---

# Events (`events/`)

Define plain Go structs for domain events:

```go
type UserRegistered struct {
    User models.User
}
```

Register listeners in `app/providers/app_provider.go`:

```go
events.Listen(func(e appevents.UserRegistered) {
    _ = queue.Dispatch(jobs.SendWelcomeEmail{
        Email: e.User.Email,
        Name:  e.User.Name,
    })
})
```

Dispatch anywhere:

```go
events.Dispatch(appevents.UserRegistered{User: user})
```
