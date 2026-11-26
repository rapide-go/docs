---
title: Authorization (Gates & Policies)
description: Type-safe generic authorization gates and model policies.
---

# Authorization (`auth/gate/`)

## Defining Gates

Register gates in `app/providers/app_provider.go`:

```go
gate.Define("delete-post", func(u models.User, p models.Post) bool {
    return u.ID == p.UserID
})

// Global super-admin override:
gate.Before(func(u models.User, ability string) (allowed bool, decided bool) {
    if u.Role == "superadmin" {
        return true, true
    }
    return false, false
})
```

## Checking Authorization in Controllers

```go
if err := gate.Authorize(user, "delete-post", post); err != nil {
    return err // returns 403 Forbidden
}

if gate.Allows(user, "delete-post", post) {
    // ...
}
```
