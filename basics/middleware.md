---
title: Middleware
description: Built-in security headers, CORS, rate limiting, request IDs, logging, recovery, signed URLs, and maintenance mode.
---

# Middleware (`http/middleware/`)

## Default Global Stack

Attach Rapide's hardened global web stack in one call:

```go
rapide.WithMiddleware(middleware.WebDefaults(
    // optional extra middleware...
)...)
```

`WebDefaults` includes: `RequestID`, `Recover`, `SecurityHeaders`, `Logger`, `CORS`, `lang.Middleware`, and `session.MiddlewareFromConfig`.

## Built-In Middleware Reference

| Middleware | Purpose |
| :--- | :--- |
| `middleware.RequestID()` | Sets `X-Request-ID` and attaches request-scoped `slog.Logger` |
| `middleware.Recover()` | Catches panics and returns safe `500` responses |
| `middleware.Logger()` | Logs method, path, status, bytes, and latency |
| `middleware.SecurityHeaders(...)` | `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, optional CSP, auto HSTS |
| `middleware.CORS(...)` | Allowlist origins (`WithAllowOrigins`), `Vary: Origin`, safe `WithAllowCredentials` (blocked on `*`) |
| `middleware.Throttle(limit, window)` | Per-IP fixed-window rate limiter backed by `http/ratelimit` (auto-pruning, emits `X-RateLimit-*` & `Retry-After`) |
| `middleware.ThrottleNamed(name)` | Enforces a named rate limiter registered via `ratelimit.For(name, fn)` |
| `middleware.Signed(secret)` | Verifies HMAC-SHA256 signed URLs |
| `middleware.NewMaintenanceMode()` | `Down(secret, retryAfter)` / `Up()` returning `503` + bypass via `?secret=`, cookie, or header |

## Named Rate Limiters (`http/ratelimit/`)

Register dynamic per-user or per-IP limits once in your `AppProvider` and apply them anywhere with `middleware.ThrottleNamed`:

```go
ratelimit.For("api", func(c *ctx.Ctx) ratelimit.Limit {
    if u, ok := auth.User[models.User](c); ok {
        return ratelimit.PerMinute(120).By(fmt.Sprint(u.ID))
    }
    return ratelimit.PerMinute(30)
})

api.Use(middleware.ThrottleNamed("api"))
```

## Writing Custom Middleware

```go
func RequireAdmin() router.Middleware {
    return func(next router.Handler) router.Handler {
        return func(c *ctx.Ctx) error {
            u, err := auth.MustUser[models.User](c)
            if err != nil || !u.IsAdmin {
                return ctx.Forbidden("admin access required")
            }
            return next(c)
        }
    }
}
```
