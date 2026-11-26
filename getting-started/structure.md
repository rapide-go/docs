---
title: Directory Structure
description: Understand Rapide's modern application directory layout.
---

# Directory Structure

## Monorepo Layout (`github.com/rapide-go`)

```text
├── docs/       # Feature-by-feature Rapide documentation manual
├── inertia/    # Standalone Inertia.js v3 Go library (github.com/rapide-go/inertia-go-go)
├── rapide/     # Zero-dependency Go 1.27 core framework (github.com/rapide-go/rapide)
├── starter/    # Full-stack Inertia + Svelte 5 + SQLite reference app
├── watch/      # Real-time observability dashboard (github.com/rapide-go/watch)
└── go.work     # Multi-module Go workspace
```

## Application Layout

Rapide applications follow Rapide's clean, predictable directory layout:

```text
my-app/
├── main.go                       # Dual-mode CLI + HTTP entrypoint
├── go.mod
├──.env.example
├── app/
│   ├── events/                   # Typed event structs
│   ├── http/
│   │   ├── controllers/          # Pointer-receiver controllers + default var
│   │   ├── middleware/           # Custom route middleware
│   │   └── requests/             # Typed FormRequest DTOs
│   ├── jobs/                     # Background queue.Job structs
│   ├── models/                   # ORM models embedding model.Model
│   └── providers/
│       └── app_provider.go       # Gates, observers & event listeners
├── bootstrap/
│   ├── app.go                    # Application::configure equivalent (rapide.New)
│   └── providers.go              # App providers & framework provider overrides
├── config/                       # Typed config structs (app, auth, cache, database,...)
├── database/
│   └── migrations/               # Reversible migrations + self-registering registry.go
├── public/
│   └── embed.go                  # //go:embed all:build (auto-registered)
├── resources/                    # Views & Svelte/React/Vue Inertia pages
├── routes/
│   ├── web.go                    # Stateful web routes
│   ├── api.go                    # JSON API routes
│   └── console.go                # Scheduled tasks (auto-registered)
└── storage/                      # Local SQLite database, uploads & logs
```
