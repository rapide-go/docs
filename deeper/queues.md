---
title: Queues, Chains & Batches
description: In-process goroutine worker pools and persistent SQL-backed queues.
---

# Queues

Rapide runs background jobs in-process—no external Redis or Supervisor required.

## In-Memory Worker Pool

```go
pool := queue.NewPool(4, 256)

// Start & stop cleanly via rapide.Server:
srv := rapide.NewServer(cfg.Server, r,
	rapide.WithBackground("queue", func(ctx context.Context) error {
		pool.Start(ctx)
		<-ctx.Done()
		return pool.Stop(context.Background())
	}),
)

// Dispatch a job:
_ = pool.Push(queue.JobFunc(func(ctx context.Context) error {
	return mailer.Send(ctx, msg)
}))
```

## Persistent SQL Queue (`queue.SQLStore`)

```go
qStore, err := queue.NewSQLStore(db.SQL(), dialect.SQLite{})
qStore.Handle("send_welcome", func(ctx context.Context, p WelcomePayload) error {
	return mailer.Send(ctx, ...)
})
_ = qStore.Push(ctx, "default", "send_welcome", WelcomePayload{UserID: 1}, 3)
```

Run `qStore.RunWorker(ctx, "default", 250*time.Millisecond)` via `rapide.WithBackground`.
