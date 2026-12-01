---
title: Deployment
description: Building and deploying Rapide as a single self-contained binary.
---

# Deployment

Rapide compiles your Go backend, SQL migrations, and embedded Vite assets (`embed.FS`) into a single binary.

## Build Production Assets & Binary

```bash
cd starter
npm run build
CGO_ENABLED=0 go build -ldflags="-s -w" -o app .
```

## Production Environment

```env
APP_ENV=production
APP_DEBUG=false
APP_ADDR=:8080
DB_DRIVER=sqlite
DB_DSN=/var/lib/app/database.sqlite
LOG_CHANNEL=json
```

`rapide.Server` handles `SIGINT` / `SIGTERM` graceful shutdown and drains active HTTP connections and background workers cleanly.
