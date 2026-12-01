---
title: Broadcasting (SSE)
description: In-process Server-Sent Events (SSE) pub/sub hub.
---

# Broadcasting (SSE)

`rapide/broadcasting` provides an in-process `Hub` and a standard `http.HandlerFunc` SSE endpoint:

```go
hub := broadcast.NewHub()

r.HandleHTTP(http.MethodGet, "/events/{channel}", broadcast.SSEHandler(hub, "announcements"))

// Publish from any handler or background worker:
_ = hub.PublishJSON("announcements", "post.created", map[string]any{"id": 1})
```
