---
title: Socialite (OAuth2 Social Login)
description: Zero-dependency GitHub, Google, and Discord OAuth2 login drivers managed via config/services.go.
---

# Socialite OAuth2 (`auth/socialite/`)

Rapide boots `socialite.ServiceProvider{}` automatically and registers **GitHub**, **Google**, and **Discord** drivers whenever their credentials are set in `.env` / `config/services.go`.

## Configuration (`.env`)

```env
GITHUB_CLIENT_ID=your-client-id
GITHUB_CLIENT_SECRET=your-client-secret
GITHUB_REDIRECT_URI=http://localhost:8080/auth/github/callback
```

## Redirect & Callback Flow

```go
// 1. Redirect user to provider with CSRF state:
r.Get("/auth/github", func(c *ctx.Ctx) error {
    state := socialite.GenerateState()
    session.Current(c).Set("oauth_state", state)
    return c.Redirect(302, socialite.Driver("github").AuthCodeURL(state))
})

// 2. Exchange authorization code for normalized profile:
r.Get("/auth/github/callback", func(c *ctx.Ctx) error {
    expected, _ := session.Current(c).Get("oauth_state")
    if c.Query("state") != expected {
        return ctx.Forbidden("invalid oauth state")
    }
    u, err := socialite.Driver("github").Exchange(c.Request.Context(), c.Query("code"))
    if err != nil {
        return err
    }
    // u.ID, u.Name, u.Email, u.Avatar, u.AccessToken
    return loginOrCreateUser(c, u)
})
```
