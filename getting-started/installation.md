---
title: Installation
description: Requirements, workspace setup, and running your first idiomatic Go 1.27 Rapide application.
---

# Installation

## Requirements

- **Go 1.27.1+** (uses Go 1.27 generic receiver methods, `encoding/json/v2`, `uuid`, `slog.NewMultiHandler`, `http.NewCrossOriginProtection`, `os.Root`, and `iter.Seq2`)
- **Node.js 20+** (only if using the Inertia + Svelte 5 + Vite frontend in `starter/`)

## Running the Workspace Tests

```bash
go test -count=1 ./inertia/... ./watch/... ./rapide/... ./starter/...
```

## Starting the Reference App

```bash
cd starter
go run .
```

The server listens on `:8080` by default (`APP_ADDR`), with `/_watch` observability, `/up` health checks, and `/docs` OpenAPI 3.1 UI mounted automatically.
