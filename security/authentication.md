---
title: Authentication & Email Verification
description: Stateful session auth, Bearer tokens, JWTs, automatic session fixation protection, and signed email verification.
---

# Authentication (`auth/`)

## Stateful Web Auth

```go
// Log in (automatically regenerates session ID + CSRF token):
if err := auth.Login(c, user.ID); err != nil {
    return err
}

// Log out (invalidates & rotates session):
auth.Logout(c)
```

Protect routes with `auth.SessionRedirect` (redirects unauthenticated browsers to `/login`, or returns `401` when `c.WantsJSON()` is true) or `auth.Session` (always returns `401`):

```go
webAuth := auth.SessionRedirect("/login", func(userID any) (models.User, error) {
    return query.Query[models.User]().Find(userID)
})

r.Get("/dashboard", controllers.Dashboard.Index, webAuth)
r.Post("/posts/{id}/delete", controllers.Blog.Destroy, webAuth)
```

Read or check the current user anywhere:

```go
user, ok := auth.User[models.User](c)
user, err := auth.MustUser[models.User](c) // returns 401 if unauthenticated
loggedIn := auth.Check[models.User](c)
isGuest := auth.Guest[models.User](c)

// Or resolve lazily from session & cache on ctx.Ctx:
user, ok = auth.ResolveSession(c, func(id any) (models.User, error) {
    return query.Query[models.User]().Find(id)
})
```

## Bearer & JWT Guards

```go
// Custom bearer resolver:
auth.Bearer(resolveToken)

// HS256 JWT (rejects alg:none & empty secret):
token, err := jwt.Sign(MyClaims{RegisteredClaims: jwt.Expiring("42", time.Hour)}, secret)
claims, err := jwt.Verify[MyClaims](token, secret)
```

## Email Verification (`auth/verify.go`)

```go
link, err := auth.VerificationURL(appURL, user.ID, user.Email, appKey, time.Hour)
err = auth.VerifyEmailLink(link, user.Email, appKey)

// Protect routes (user implements auth.Verifiable):
r.Get("/billing", controllers.Billing.Index, webAuth, auth.Verified())
```
