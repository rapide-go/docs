---
title: Installation
description: Install Go 1.27+, the Rapide CLI, and launch your first single-binary application.
---

# Installation

## Requirements

- **Go 1.27+** (uses Go 1.27 generic methods, `new(expr)`, `os.Root`, `net/http.ServeMux`, `iter.Seq`, and `crypto/pbkdf2`).
- Zero external runtime dependencies — no Redis, PHP-FPM, or Nginx required to start.

## Install the CLI

```bash
go install github.com/rapide-go/rapide/cmd/rapide@latest
```

## Create a New Application

```bash
rapide new my-app
cd my-app
rapide key:generate
rapide dev
```

Your application is now live at `http://localhost:8080` with automatic hot reloading for `.go`, `.html`, `.env`, and Vite assets.

## Verify Health & API Docs

- **Health check:** `GET http://localhost:8080/up`
- **Auto-generated OpenAPI 3.1 Docs:** `GET http://localhost:8080/docs`
