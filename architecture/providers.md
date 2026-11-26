---
title: Service Providers
description: Organize application startup with Register/Boot phases, automatic core defaults, and type-based overrides.
---

# Service Providers

## Built-In Defaults (Zero Boilerplate)

`rapide.New(...)` automatically loads all core framework providers (`config`, `log`, `database`, `session`, `lang`, `socialite`, `cache`, `storage`, `mail`, `queue`, `schedule`). You never need to register empty defaults like `lang.Provider{}` or `cache.Provider{}`.

## Registering & Overriding Providers (`bootstrap/providers.go`)

Only list your application providers and any framework provider you want to **override** (matched by concrete type, preserving boot order):

```go
package bootstrap

func Providers() []foundation.Provider {
    return []foundation.Provider{
        // Replaces the default queue.Provider in place:
        queue.Provider{
            Queues: map[string]queue.PoolConfig{
                "emails": {Workers: 2, Buffer: 128},
            },
        },
        inertia.Provider{ManifestFS: public.BuildFS, Watch: true},
        providers.AppProvider{},
    }
}
```

## Writing a Custom Provider

```go
type AppProvider struct {
    foundation.BaseProvider
}

func (AppProvider) Register(app *foundation.App) error {
    // Bind services into app.Container
    return nil
}

func (AppProvider) Boot(app *foundation.App) error {
    // Wire gates, model observers, event listeners & shutdown hooks
    return nil
}
```
