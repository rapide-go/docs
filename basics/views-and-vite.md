---
title: Views & Vite
description: HTML templates, typed views, pure Go HTML nodes, Datastar SSE, and Vite asset serving.
---

# Views & Vite

## HTML Templates (`view`)

```go
eng, err := view.NewFromFS(viewsFS, "views")
if err != nil {
	return err
}

// In handler:
return eng.Render(w, r, "home.html", map[string]any{"Heading": "Hello"})
```

For compile-time checked data structs:

```go
var HomeView = view.Define[HomeData]("home.html")
return HomeView.Render(eng, w, r, HomeData{Heading: "Hello"})
```

## Pure Go HTML & Datastar (`http/html`, `http/datastar`)

- `html.Page(func(r *http.Request) (html.Node, error))` adapts pure Go `html.Node` trees into `rapide.HandlerFunc`.
- `datastar.Action[S](func(w, r, sse, signals) error)` streams DOM morphs and signal updates over SSE.

## Vite Production Assets

Embed `public/build` in `embed.FS` and serve it with `r.Static("/build/", buildFS)`.
