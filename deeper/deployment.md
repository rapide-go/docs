---
title: Deployment
description: Compile zero-CGO single binaries and deploy with zero downtime using rapide build and rapide deploy.
---

# Deployment

## Build a Single Production Binary

```bash
rapide build --os linux --arch amd64
```

Produces a stripped, zero-CGO static binary containing your Go server, migrations, queue workers, scheduler, and embedded Vite frontend assets.

## Scaffold Production Infrastructure

```bash
rapide deploy:init
```

Generates:
- `Dockerfile` (minimal multi-stage container)
- `Caddyfile` (automatic HTTPS reverse proxy)
- `systemd` unit file
- `deploy.json`

## Zero-Downtime SSH Deploy

```bash
rapide deploy
```

Uploads the compiled binary, switches atomically, and verifies `/up` health before completing.
