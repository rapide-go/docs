---
title: Logging
description: Structured slog logging with text, JSON, file, daily rotation, and stack channels.
---

# Logging (`log/`)

## Configuration (`.env`)

```env
LOG_CHANNEL=text   # "text", "json", "file", "daily", or "stack"
LOG_LEVEL=info     # "debug", "info", "warn", "error"
LOG_PATH=storage/logs/rapide.log
```

## Logging with Request Context

`middleware.RequestID()` attaches a request-scoped `slog.Logger` containing `request_id`:

```go
middleware.LoggerFrom(c).Info("order created", "order_id", order.ID)
```
