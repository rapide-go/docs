---
title: Inertia.js v3
description: Full-stack Inertia.js v3 integration with sessions, validation errors, typed pages, and Live SSE props.
---

# Inertia.js v3

`rapide/http/inertia` bridges `github.com/rapide-go/inertia-go` with Rapide's `http.Handler` middleware and `session`.

## Middleware Setup

```go
inertiaCfg := igo.NewConfig()
inertiaMW := inertia.MiddlewareWith(inertiaCfg, func(r *http.Request, in *igo.Inertia) {
	if u, ok := auth.FromContext[models.User](r.Context()); ok {
		in.Share("auth", map[string]any{"user": u})
	}
})
```

## Rendering, Redirects & Validation Errors

```go
return inertia.Render(w, r, "Blog/Index", igo.Props{"posts": posts})
return inertia.RenderStruct(w, r, "Blog/Show", ShowProps{Post: post})

// Flash & redirect (303 See Other):
inertia.FlashSession(r.Context(), "status", "Published!")
return inertia.Redirect(w, r, "/posts/"+slug)

// Validation errors:
return inertia.BackWithErrors(w, r, map[string]string{"title": "required"})
```

## Live Inertia Props (SSE)

```go
// Mount multiplexed SSE endpoint:
inertia.MountLive(r, hub, authReg) // default: /_inertia/live

// Trigger client partial reload from any handler or worker:
_ = inertia.NotifyLive(hub, "dashboard", "post.created")
```
