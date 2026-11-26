---
title: Security & Production Hardening
description: Production security checklist covering headers, session fixation, os.Root storage, CSRF, SQLi, and rate limiting.
---

# Security & Production Hardening

Rapide ships with hardened defaults across every layer:

- **Error Handling:** `ctx.DebugMode` defaults to `false`; unhandled 500s log internally via `slog` and never leak stack traces or SQL.
- **Request Limits & JSON Smuggling:** `ctx.Bind[T]` enforces `ctx.MaxBodyBytes` (2 MiB → `413`) and rejects trailing JSON tokens; `ctx.BindStrict[T]` also rejects unknown fields.
- **SQL Injection:** All values use dialect placeholders (`?` / `$1`); all dynamic table and column identifiers pass `dialect.ValidateIdentifier`.
- **Session Fixation & CSRF:** `auth.Login` calls `sess.Regenerate()` (rotating session ID + CSRF token and deleting the old ID); `auth.Logout` calls `sess.Invalidate()`. Cookies default to `HttpOnly`, `SameSite=Lax`, and auto `Secure` on HTTPS.
- **Security Headers:** `middleware.SecurityHeaders()` sets `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, optional CSP, and auto HSTS.
- **CORS:** `middleware.CORS` supports exact `WithAllowOrigins(...)` allowlists with `Vary: Origin` and refuses `Access-Control-Allow-Credentials: true` alongside wildcard `*`.
- **Storage Confinement:** `storage.Local` uses Go's `os.OpenRoot` to prevent both `../` traversal and symlink escapes at the OS level.
- **Crypto & Auth:** Empty JWT secrets are rejected, PBKDF2 checks enforce safe iteration bounds (`10k..5M`), Sanctum stores only SHA-256 hashes, and SMTP rejects CRLF header/envelope injection.
- **Rate Limiting:** Protect auth & public write endpoints with `middleware.Throttle(10, time.Minute)`.
