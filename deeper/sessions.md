---
title: Sessions
description: Cookie-backed in-memory and persistent SQL sessions with flash data, CSRF tokens, and fixation protection.
---

# Sessions (`session/`)

## Configuration (`.env`)

```env
SESSION_DRIVER=sql       # "memory" (default) or "sql"
SESSION_COOKIE=rapide_session
SESSION_LIFETIME=2h
SESSION_TABLE=sessions
```

`session.Provider{}` boots automatically in `rapide.New(...)` and auto-creates the `sessions` table when `SESSION_DRIVER=sql`.

## Reading & Writing Session Data

```go
sess := session.Current(c)
sess.Set("theme", "dark")

if val, ok := sess.Get("theme"); ok {
    // ...
}

// One-time flash messages:
sess.Flash("status", "Saved!")
msg, ok := sess.Pull("status")

// CSRF & fixation protection:
token := sess.CSRFToken()
sess.Regenerate() // called automatically by auth.Login
sess.Invalidate() // called automatically by auth.Logout
```

Attach `session.VerifyCSRF()` on mutating web routes to validate `X-CSRF-Token` or `_token` in constant time.
