---
title: Sessions
description: Cookie-backed Memory and SQL session stores using standard http.Handler middleware and r.Context().
---

# Sessions

## Setup

```go
sessStore, err := session.NewSQLStore(db.SQL(), dialect.SQLite{})
// or: sessStore := session.NewMemoryStore()

r.Use(session.MiddlewareWithStore(cfg.Session.Cookie, cfg.Session.Lifetime, sessStore))
```

## Reading & Writing Session State

```go
sess := session.FromContext(r.Context())
sess.Set("theme", "dark")
val, ok := sess.Get("theme")

// One-time flash data:
sess.Flash("status", "Saved!")
msg, ok := sess.Pull("status")

// Rotate ID (called automatically by auth.Login / auth.Logout):
sess.Regenerate()
sess.Invalidate()
```
