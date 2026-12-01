---
title: Socialite (OAuth2)
description: Zero-dependency OAuth2 social login for GitHub, Google, Discord, and custom providers.
---

# Socialite (OAuth2)

`auth/socialite` provides explicit OAuth2 provider instances with no global registry.

## Usage

```go
gh := socialite.GitHub(cfg.GitHubID, cfg.GitHubSecret, "https://app.test/auth/github/callback")

// 1. Redirect user
state := socialite.GenerateState()
sess.Set("oauth_state", state)
return rapide.Redirect(w, r, gh.AuthCodeURL(state))

// 2. Exchange code in callback
user, err := gh.Exchange(r.Context(), r.URL.Query().Get("code"))
```
