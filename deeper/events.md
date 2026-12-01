---
title: Events
description: Type-safe in-process event bus and multi-channel notifications.
---

# Events & Notifications

## Typed Event Bus (`rapide/events`)

```go
bus := events.NewBus()
bus.Listen(func(e UserRegistered) {
	// handle event
})
bus.Dispatch(UserRegistered{UserID: 42})
```

## Multi-Channel Notifications (`rapide/notifications`)

Wire `notify.NewDispatcher(mailer, hub, notifStore)` explicitly and call `dispatcher.Send(ctx, recipient, notification)`.
