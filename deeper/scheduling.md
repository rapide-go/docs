---
title: Task Scheduling
description: In-process cron-style task scheduling tied to rapide.Server.
---

# Task Scheduling

`rapide/console/scheduling` runs recurring tasks in-process with overlap protection and panic recovery:

```go
sched := schedule.New(logger)
sched.Call(func(ctx context.Context) error {
	return sessStore.Sweep(ctx, time.Now())
}).EveryFiveMinutes().Name("session.sweep").WithoutOverlapping()

srv := rapide.NewServer(cfg.Server, r,
	rapide.WithBackground("scheduler", sched.Run),
)
```
