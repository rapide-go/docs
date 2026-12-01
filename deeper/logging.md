---
title: Logging
description: Structured logging with log/slog, daily rotation, and Go 1.26 slog.NewMultiHandler.
---

# Logging

`rapide/log` returns a standard `*slog.Logger` and an optional `io.Closer` (for file/daily channels), fanning out to extra handlers via Go 1.26’s `slog.NewMultiHandler`:

```go
logger, logCloser, err := applog.New(cfg.Log, watch.LogHandler())
if err != nil {
	return err
}
defer logCloser.Close()
```

Supported `LOG_CHANNEL` values: `text`, `json`, `file`, `daily`, `stack`.
