---
title: Artisan CLI
description: Scaffold code, run hot-reload dev servers, manage migrations, and deploy single binaries with the Rapide CLI.
---

# Artisan CLI (`rapide`)

## Global Scaffolding & Deploy Commands

| Command | Description |
| :--- | :--- |
| `rapide new <name>` | Scaffold a new Rapide application |
| `rapide dev` / `rapide serve` | Run with built-in zero-dependency hot reloading |
| `rapide key:generate` | Generate a cryptographically random `APP_KEY` in `.env` |
| `rapide make:model Post [-m] [-c]` | Generate model (+ optional migration & controller) |
| `rapide make:controller Post` | Generate pointer-receiver controller + `var Post = &PostController{}` |
| `rapide make:migration <name>` | Generate a timestamped reversible migration |
| `rapide make:provider <Name>` | Generate a service provider |
| `rapide make:job <Name>` | Generate a typed `queue.Job` |
| `rapide add <module>` | Install a Go package and auto-discover `rapide.json` providers |
| `rapide build [--os linux --arch amd64]` | Build a stripped, zero-CGO production binary |
| `rapide deploy:init` | Scaffold `Dockerfile`, `Caddyfile`, systemd unit, and `deploy.json` |
| `rapide deploy` | Zero-downtime SSH single-binary deploy with `/up` health check |

## App-Local Commands (`go run . <cmd>`)

| Command | Description |
| :--- | :--- |
| `serve` | Start HTTP server, queue workers & scheduler |
| `route:list` | Print all registered HTTP routes & names |
| `migrate` / `migrate:status` | Apply pending migrations or inspect status |
| `migrate:rollback` / `migrate:fresh` | Roll back last batch or reset & re-migrate |
| `queue:work` | Run background workers standalone |
| `schedule:list` / `schedule:work` | Inspect or run scheduled tasks |
| `cache:clear` | Flush the active cache store |
| `gen:ts [dir]` | Generate TypeScript `types.ts`, `routes.ts`, and `live.ts` bindings |
