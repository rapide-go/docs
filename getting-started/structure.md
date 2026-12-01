---
title: Directory Structure
description: Layout of the Rapide workspace and starter application.
---

# Directory Structure

## Workspace Modules (`go.work`)

| Directory | Module | Purpose |
| :--- | :--- | :--- |
| `rapide/` | `github.com/rapide-go/rapide` | Zero-dependency Go 1.27 web framework |
| `inertia/` | `github.com/rapide-go/inertia-go` | Framework-agnostic Inertia.js v3 Go adapter |
| `watch/` | `github.com/rapide-go/watch` | Real-time `/_watch` observability dashboard |
| `starter/` | `starter` | Reference full-stack app (Inertia + Svelte 5 + SQLite + sqlc) |

## Starter App Layout

```text
starter/
├── main.go                 # Loads config, boots NewApp, runs Server
├── sqlc.yaml               # Optional sqlc configuration
├── config/
│   └── config.go           # Typed AppConfig struct
├── bootstrap/
│   └── app.go              # Explicit dependency wiring (NewApp)
├── routes/
│   ├── routes.go           # Web & API route registration
│   └── routes_test.go      # Parallel integration tests
├── app/
│   ├── models/             # Plain Go domain structs
│   ├── store/              # sqlc-generated type-safe queries
│   └── http/handlers/      # Struct handlers with explicit dependencies
├── database/
│   ├── migrations/         # Schema migrations
│   └── sql/                # schema.sql & queries.sql for sqlc
└── public/
    └── embed.go            # //go:embed all:build
```
