---
title: Middleware
description: Standard func(http.Handler) http.Handler middleware stack including RequestID, Recover, SecurityHeaders, CORS, and stdlib CSRF.
---

# Middleware

In Rapide, `rapide.Middleware` is a type alias for the standard Go middleware signature:

```go
type Middleware = func(http.Handler) http.Handler
```

Any third-party `net/http` middleware works directly with `r.Use(...)`, `g.Use(...)`, or per-route middleware arguments.

## Built-in Stack (`middleware.WebDefaults`)

```go
r.Use(middleware.WebDefaults(logger,
	watch.Middleware(),
	session.MiddlewareWithStore(cfg.Session.Cookie, cfg.Session.Lifetime, sessStore),
	inertiaMiddleware,
)...)
```

`middleware.WebDefaults(logger)` includes:
- `middleware.RequestID(logger)` — generates UUIDv7 (`uuid.NewV7()`) `X-Request-ID` and attaches a request-scoped `*slog.Logger` to `r.Context()`
- `middleware.Recover(logger)` — recovers panics, logs stack trace, returns `500` JSON
- `middleware.SecurityHeaders()` — `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, and conditional HSTS
- `middleware.Logger(logger)` — logs method, path, `r.Pattern`, status, bytes, and latency
- `middleware.CORS()` — hardened CORS with `Vary: Origin` and preflight handling
- `middleware.CSRF(nil)` — wraps Go 1.25's `http.NewCrossOriginProtection()` (`Sec-Fetch-Site` / `Origin` check)

## Additional Middleware

- `middleware.Throttle(limit, window)` / `ratelimit.Limiter`
- `middleware.MaintenanceMode` (`503` with `Retry-After` and secret bypass)
- `middleware.Signed(secret)` (HMAC-SHA256 signed URL verification)
