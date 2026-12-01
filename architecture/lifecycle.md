---
title: Server Lifecycle
description: Production HTTP server timeouts, background workers, graceful shutdown, and LIFO cleanup hooks.
---

# Server Lifecycle

`rapide.Server` coordinates your `http.Server`, background goroutines (`queue`, `scheduler`), OS signal handling (`SIGINT`/`SIGTERM`), and resource cleanup.

## Creating & Running a Server

```go
srv := rapide.NewServer(cfg.Server, r,
	rapide.WithLogger(logger),
	rapide.WithBackground("queue", func(ctx context.Context) error {
		pool.Start(ctx)
		<-ctx.Done()
		return pool.Stop(context.Background())
	}),
	rapide.WithBackground("scheduler", sched.Run),
	rapide.WithCleanup("db", db.Close),
)

if err := srv.RunUntilSignal(); err != nil {
	log.Fatal(err)
}
```

## Shutdown Sequence

1. `RunUntilSignal()` listens for `os.Interrupt` / `syscall.SIGTERM` via `signal.NotifyContext`.
2. `httpSrv.Shutdown(shutdownCtx)` drains active HTTP requests up to `cfg.ShutdownTimeout` (default `15s`).
3. Background worker contexts are cancelled and `Run` waits for all worker goroutines to exit.
4. `WithCleanup` hooks execute in **LIFO** (last-in, first-out) order so dependent resources close cleanly.

## ServerConfig Defaults

```go
type ServerConfig struct {
	Addr              string        `env:"APP_ADDR" default:":8080"`
	ReadTimeout       time.Duration `env:"HTTP_READ_TIMEOUT" default:"10s"`
	ReadHeaderTimeout time.Duration `env:"HTTP_READ_HEADER_TIMEOUT" default:"5s"`
	WriteTimeout      time.Duration `env:"HTTP_WRITE_TIMEOUT" default:"30s"`
	IdleTimeout       time.Duration `env:"HTTP_IDLE_TIMEOUT" default:"120s"`
	ShutdownTimeout   time.Duration `env:"HTTP_SHUTDOWN_TIMEOUT" default:"15s"`
	MaxHeaderBytes    int           `env:"HTTP_MAX_HEADER_BYTES" default:"1048576"`
}
```
