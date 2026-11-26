---
title: Queues, Chains & Batches
description: In-process goroutine worker pools, persistent SQL queues with failed_jobs, delayed jobs, chains, and batches.
---

# Queues (`queue/`)

## Dispatching Background Jobs

```go
type SendWelcomeEmail struct {
    Email string
    Name  string
}

func (j SendWelcomeEmail) Handle(ctx context.Context) error {
    return mail.Send(ctx, *mail.NewMessage().AddTo(j.Email).SetSubject("Welcome, "+j.Name))
}

// Dispatch immediately or after a delay:
_ = queue.Dispatch(SendWelcomeEmail{Email: "ada@rapide.test", Name: "Ada"})
queue.DispatchAfter(5*time.Minute, SendWelcomeEmail{Email: "ada@rapide.test", Name: "Ada"})
```

## Persistent SQL Queue & `failed_jobs` (`queue/sql.go`)

Survives binary restarts with zero Redis:

```go
store, _ := queue.NewSQLStore(query.DB(), query.DefaultDialect)

store.Handle("send_invoice", func(ctx context.Context, p InvoicePayload) error {
    return sendInvoice(ctx, p.OrderID)
})

_ = store.Push(ctx, "default", "send_invoice", InvoicePayload{OrderID: 42}, 3)
_ = store.PushAfter(ctx, 10*time.Minute, "default", "send_invoice", InvoicePayload{OrderID: 43}, 3)

// Inspect & retry permanently failed jobs:
failed, _ := store.FailedJobs(ctx)
_ = store.RetryFailed(ctx, failed[0].ID)
```

## Job Chains & Batches (`queue/bus.go`)

```go
chain := queue.NewChain(step1, step2, step3).Catch(onErr)

batch := queue.NewBatch(jobA, jobB, jobC).
    Then(func() { slog.Info("all succeeded") }).
    Catch(onErr).
    Finally(func() { slog.Info("done") })
```
