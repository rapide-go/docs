---
title: Inertia.js v3
description: Build Svelte 5, React, or Vue SPAs powered by classic Rapide controllers, sessions, and validation.
---

# Inertia.js v3 (`http/inertia/`)

Build modern SPAs in **Svelte 5, React, or Vue** without writing a separate REST API.

## Setup (`bootstrap/providers.go`)

```go
inertia.Provider{ManifestFS: public.BuildFS, Watch: true}
```

Attach the middleware in `bootstrap/app.go` with `inertia.ShareAuth` to share `auth.user` on every page automatically:

```go
rapide.WithMiddleware(middleware.WebDefaults(
    inertia.MiddlewareFromConfig(inertia.ShareAuth(func(id any) (models.User, error) {
        return query.Query[models.User]().Find(id)
    })),
)...)
```

## Rendering Pages from Controllers

```go
func (ctrl *BlogController) Index(c *ctx.Ctx) error {
    posts, err := query.Query[models.Post]().Latest().Get()
    if err != nil {
        return err
    }
    return inertia.Render(c, "Blog/Index", igo.Props{
        "posts": posts,
    })
}
```

## Flash Messages & Validation Errors

```go
inertia.FlashSession(c, "status", "Post published!")
return inertia.Redirect(c, "/dashboard")

// Redirect back (303) with validation error bag:
return inertia.BackWithErrors(c, map[string]string{
    "title": "Title is required.",
})
```

## Real-Time Live Props (`/_inertia/live`)

Auto-refresh specific Inertia props in connected browsers whenever server events fire — no WebSocket server or Redis required:

```go
// 1. Enable the multiplexed SSE endpoint in bootstrap/app.go:
rapide.WithLiveInertia()

// 2. Mark props as live in a controller:
return inertia.Render(c, "Dashboard", igo.Props{
    "stats": inertia.Live(stats, "dashboard", "post.created"),
})

// 3. Bridge typed domain events in AppProvider (or call inertia.NotifyLive directly):
inertia.LiveOnEvent[events.PostPublished]("dashboard", "post.created")

// 4. Authorize private/presence channels (fail-closed by default):
inertia.AuthorizeLive("private.team.*", func(c *ctx.Ctx, channel string) bool {
    return auth.Check[models.User](c)
})
```

On the frontend, import `connectLiveProps` from the generated `resources/js/rapide/live.ts` to subscribe over native `EventSource` and trigger targeted `router.reload({ only })` refreshes.

## Framework-Agnostic `github.com/rapide-go/inertia-go-go` Contracts

The standalone `github.com/rapide-go/inertia-go-go` package uses `net/http` by default (`WrapRequest`, `Middleware`, `Send`), and also exports optional contracts (`RequestAdapter`, `ResponseAdapter`, `SessionAdapter`, `Logger`) for non-`net/http` frameworks like Fiber/fasthttp.
