---
title: Real-Time Broadcasting (SSE)
description: In-process pub/sub channel hub and Server-Sent Events streaming with zero Pusher/Redis required.
---

# Broadcasting (`broadcasting/`)

Rapide includes an in-process pub/sub `Hub` and SSE streaming handler:

```go
// Subscribe endpoint:
r.Get("/events/{channel}", func(c *ctx.Ctx) error {
    return broadcast.SSEHandler(c.Param("channel"))(c)
})

// Publish from any controller, job, or observer:
_ = broadcast.Publish("orders", "order.paid", map[string]any{
    "order_id": 42,
    "amount":   9900,
})
```
