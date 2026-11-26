---
title: Service Container
description: Type-safe Go 1.27 generic IoC container with singletons, factories, child scopes, and zero string keys.
---

# Service Container (`container/`)

Rapide's IoC container keys every binding by `reflect.TypeFor[T]()` and exposes **Go 1.27 generic methods** directly on `*container.Container`.

## Binding Services

```go
// Bind a concrete instance or interface
app.Container.Bind(myService)
app.Container.Bind[cache.Store](memStore)

// Lazy singleton (resolved once, safe for nested resolutions)
app.Container.Singleton(func(c *container.Container) (*Billing, error) {
    return NewBilling(c.Resolve[*sql.DB]()), nil
})

// Transient factory (new instance on every Resolve)
app.Container.BindFactory(func(c *container.Container) (*Tracer, error) {
    return NewTracer(), nil
})
```

## Resolving Services

```go
billing := app.Container.Resolve[*Billing]()
billing, err := app.Container.TryResolve[*Billing]()

// Global facade helpers (using container.Default):
billing := container.Use[*Billing]()
billing, err := container.TryUse[*Billing]()
```

## Request Scopes

```go
scope := app.Container.Scope()
scope.Bind(currentTenant)
// Falls back to parent container for any unbound type
```
