---
title: Configuration
description: Manage environment variables and fluent typed config sections with zero boilerplate.
---

# Configuration

Rapide provides a clean, idiomatic Go API.env` (and optional `.env.<APP_ENV>`) at boot.

## Config Files (`config/`)

Each subsystem has its own tiny config file with `env` and `default` tags:

```go
// config/session.go
package config

import "time"

type Session struct {
    Driver   string        `env:"SESSION_DRIVER" default:"memory"`
    Cookie   string        `env:"SESSION_COOKIE" default:"rapide_session"`
    Lifetime time.Duration `env:"SESSION_LIFETIME" default:"2h"`
    Table    string        `env:"SESSION_TABLE" default:"sessions"`
}
```

## Auto-Registration (`config/register.go`)

`config/register.go` binds all sections once via `init()` so `bootstrap/app.go` needs zero manual wiring:

```go
func init() {
    rapide.RegisterConfig(All()...)
}

func All() []config.Binder {
    return []config.Binder{
        config.Section[App]("app"),
        config.Section[Auth]("auth"),
        config.Section[Cache]("cache"),
        config.Section[Database]("database"),
        config.Section[Filesystems]("filesystems"),
        config.Section[Logging]("logging"),
        config.Section[Mail]("mail"),
        config.Section[Queue]("queue"),
        config.Section[Services]("services"),
        config.Section[Session]("session"),
    }
}
```

## Reading Configuration

Go infers the return type from the fallback argument automatically:

```go
driver := config.Get("session.driver", "memory")
ttl := config.Get("session.lifetime", 2*time.Hour)
debug := config.Get("app.debug", false)

// Or resolve the entire typed struct:
appCfg := config.Use[appcfg.App]()
```

## Testing Overrides

```go
restore := config.Fake("session.driver", "memory")
defer restore()
```
