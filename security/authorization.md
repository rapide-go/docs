---
title: Authorization
description: Domain methods, typed auth.Require[U] route middleware, and auth.Authorizer RBAC permission checks.
---

# Authorization

Rapide uses a 3-tier, compile-time-checked approach to authorization—no global gate registries or reflection casts.

## 1. Domain Methods on Models (Resource Checks)

For resource-level checks (*"Can this user edit or delete this post?"*), define plain methods directly on your domain structs:

```go
func (p Post) CanDelete(u User) bool {
	return u.IsAdmin || (u.ID > 0 && p.UserID == u.ID)
}
```

In your handler:

```go
if !post.CanDelete(user) {
	return rapide.ErrForbidden
}
```

## 2. Typed Route Middleware (`auth.Require[U]`)

Protect routes or route groups with `auth.Require[U]`, which extracts the typed user from `r.Context()` (`401` if missing, `403` if the predicate returns `false`):

```go
r.Group("/admin", func(admin *rapide.Router) {
	admin.Use(webAuth, auth.Require(func(_ context.Context, u models.User) bool {
		return u.Role == "admin"
	}))
	admin.Get("/users", users.Index)
})
```

## 3. RBAC Permissions (`auth.Authorizer` & `auth.RequirePermission`)

For role/permission-based access control, implement `auth.Authorizer` on your user type:

```go
func (u User) Can(_ context.Context, permission string) bool {
	return u.Role == "admin" || slices.Contains(u.Permissions, permission)
}
```

Then enforce permissions on routes or inside handlers:

```go
// Route middleware:
r.Post("/posts", blog.Store, webAuth, auth.RequirePermission("posts.create"))

// Inside a handler or template helper:
if !auth.HasPermission(r.Context(), "posts.publish") {
	return rapide.ErrForbidden
}
```
