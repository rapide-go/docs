---
title: Production Hardening
description: Built-in CSRF (CrossOriginProtection), security headers, rate limiting, and Watch access control.
---

# Production Hardening

- **CSRF**: `middleware.CSRF(nil)` uses Go 1.25+ `http.NewCrossOriginProtection()` (Fetch Metadata `Sec-Fetch-Site` + `Origin` validation).
- **Security Headers**: `middleware.SecurityHeaders()` sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, and HSTS on TLS/proxied HTTPS requests.
- **Strict JSON**: `rapide.DecodeJSON[T]` uses `encoding/json/v2` with `RejectUnknownMembers(true)` and a 1 MiB body limit.
- **Path Traversal Prevention**: `filesystem.NewLocal(root)` uses Go 1.24+ `os.Root` to confine all file reads/writes.
- **Rate Limiting**: `middleware.Throttle(10, time.Minute)` or `ratelimit.New()`.
- **Watch Security**: `/_watch` is localhost-only by default unless `WATCH_TOKEN` or `watch.WithAuthorize(...)` is configured.
