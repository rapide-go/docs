---
title: Rapide CLI
description: Scaffolding and developer tooling via cmd/rapide.
---

# Rapide CLI

The `rapide` CLI lives in `rapide/cmd/rapide`:

```bash
go install github.com/rapide-go/rapide/cmd/rapide@latest
```

## Common Commands

- `rapide new <name>` — Scaffold a new Rapide project
- `rapide dev` / `rapide serve` — Run the development server
- `rapide watch` — Open/tail Watch observability
- `rapide deploy` — Build a single production binary
- `rapide got` — Compile `.got` templates ahead of time
