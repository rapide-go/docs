---
title: Routing
description: Go 1.22+ ServeMux routing with groups, standard http.Handler middleware, named URLs, and typed JSON handlers.
---

# Routing

`rapide.Router` wraps Go’s enhanced `net/http.ServeMux` with route groups, standard `func(http.Handler) http.Handler` middleware, error-returning handlers, and reverse URL generation.

## Basic Routes

```go
r := rapide.NewRouter(rapide.WithRouterLogger(logger))

r.Get("/{$}", homeHandler).Name("home")
r.Get("/posts/{slug}", blog.Show).Name("blog.show")
r.Post("/posts", blog.Store, webAuth).Name("blog.store")
r.Delete("/posts/{id}", blog.Destroy, webAuth).Name("blog.destroy")
```

> Note: Use `/{$}` for an exact root match so `/` does not act as a catch-all.

## Route Groups

```go
r.Group("/api", func(api *rapide.Router) {
	api.Use(apiMiddleware)
	api.Get("/users", users.Index).Name("api.users.index")
	rapide.RegisterJSON(api, http.MethodPost, "/users", users.Store).Name("api.users.store")
})
```

## Typed JSON Handlers (`RegisterJSON`)

`rapide.RegisterJSON` decodes JSON with `encoding/json/v2` (`RejectUnknownMembers(true)`), calls your pure `func(context.Context, Req) (Res, error)` function, encodes `Res` as JSON, and records `InType`/`OutType` for OpenAPI & TypeGen:

```go
rapide.RegisterJSON(api, http.MethodPost, "/users", users.Store).Name("api.users.store")
```

## Named Routes & Static Assets

```go
url, ok := r.URL("blog.show", "slug", "hello-world") // "/posts/hello-world"
r.Static("/build/", buildFS)                          // serves embedded fs.FS
```
