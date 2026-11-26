---
title: Routing
description: Define web and API routes, route groups, Go 1.27 typed handlers, RESTful resources, and named/signed URLs.
---

# Routing (`routing/`)

Built on Go's enhanced `net/http.ServeMux` (`GET /posts/{slug}`), adding groups, middleware pipelines, named routes, URL generation, and Go 1.27 generic typed handlers.

## Basic Routes

```go
r.Get("/", controllers.Blog.Index).SetName("blog.index")
r.Post("/posts", controllers.Blog.Store).SetName("blog.store")
r.Get("/posts/{slug}", controllers.Blog.Show).SetName("blog.show")
r.Post("/posts/{id}/delete", controllers.Blog.Destroy, webAuth).SetName("blog.destroy")
```

## Route Groups & Middleware

```go
r.Group("/api", func(api *router.Router) {
    api.Use(middleware.Throttle(60, time.Minute))

    api.GetTyped("/users", controllers.Users.Index).SetName("users.index")
    api.PostTyped("/users", controllers.Users.Store).SetName("users.store")
    api.DeleteTyped("/users/{id}", controllers.Users.Destroy).SetName("users.destroy")
})
```

## RESTful Resources

Register all 5 conventional REST endpoints (`index`, `store`, `show`, `update`, `destroy`) in one line:

```go
r.Resource("/posts", controllers.Blog)
```

## Named & Signed URL Generation

```go
// Substitutes {slug} and {id}; extra keys become sorted query params:
url, err := r.URL("posts.show", map[string]any{
    "slug": "hello-rapide",
    "page": 2,
})
// => "/posts/hello-rapide?page=2"

// Temporary HMAC-SHA256 signed URL:
signed, err := r.SignedURL("https://app.example.com", "posts.show", appKey, time.Hour, map[string]any{
    "slug": "hello-rapide",
})
```
