---
title: Task Scheduling
description: Define recurring cron-style tasks in routes/console.go with overlap protection.
---

# Task Scheduling (`console/scheduling/`)

Define recurring tasks in `routes/console.go` (auto-registered via `rapide.RegisterSchedule` in `init()`):

```go
func init() {
    rapide.RegisterSchedule(RegisterSchedule)
}

func RegisterSchedule(s *schedule.Scheduler) {
    s.Call(func(ctx context.Context) error {
        cache.Flush()
        return nil
    }).Name("cache:sweep").EveryFiveMinutes().WithoutOverlapping()

    s.Call(func(ctx context.Context) error {
        return sendDailyDigest(ctx)
    }).Name("digest:daily").DailyAt("08:00").WithoutOverlapping()
}
```

Inspect or run tasks from the CLI:

```bash
go run . schedule:list
go run . schedule:work
```
