---
title: Application Lifecycle & Graceful Shutdown
description: How Rapide boots providers, handles requests, and drains connections cleanly on SIGINT/SIGTERM.
---

# Application Lifecycle

## Boot Order

1. **Auto-Discovery:** `init()` registrations in `config/`, `database/migrations/`, `routes/console.go`, and `public/embed.go` populate the default registry.
2. **Register Phase:** Every provider's `Register(app)` runs in order — config loads `.env`, core services bind into `app.Container`.
3. **Booting Hooks:** `app.OnBooting(...)` callbacks execute.
4. **Boot Phase:** Every provider's `Boot(app)` runs — migrations execute, queue pools & schedulers start, observers and listeners attach.
5. **Routes & HTTP:** Global middleware, embedded static assets, routes, `/up` health check, and `/docs` OpenAPI mount on `*router.Router`.

## Graceful Shutdown

Register cleanup hooks anywhere via `app.OnShutdown`:

```go
app.OnShutdown(func(ctx context.Context) error {
    return flushMetrics(ctx)
})
```

On `SIGINT` or `SIGTERM`, `app.Serve()` stops accepting new connections, drains active HTTP requests within `ShutdownTimeout` (default 15s), and runs every shutdown hook cleanly.
