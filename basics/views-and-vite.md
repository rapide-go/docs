---
title: Views & Vite
description: Render Blade-style HTML templates with components, slots, AttrBag, and seamless Vite dev/prod asset loading.
---

# Views & Vite (`view/`)

## Blade-Style HTML Templates

Rapide's `view/` engine wraps Go's `html/template` with nested folders, `<x-card>` components, `@props`, `AttrBag` (`MergeClass`), View Composers, namespaces, and buffer pooling:

```go
engine, err := view.New(view.Config{
    FS:      resources.ViewsFS,
    Pattern: "views",
    Reload:  config.Get("app.debug", false),
})
```

```go
return view.Render(c, "blog_index.html", map[string]any{
    "Title": "Latest Posts",
    "Posts": posts,
})
```

## Vite Asset Integration (`view/vite.go`)

Automatically switches between the Vite dev server (`public/hot`) and embedded hashed production builds (`public/build/manifest.json`):

```go
// In public/embed.go (auto-registered with rapide.New):
//go:embed all:build
var BuildFS embed.FS

func init() {
    rapide.RegisterAssets(BuildFS, "build")
}
```

Emit tags in your layout via `view.ViteTags("resources/js/app.js")`.

## Pure Go HTML Fragments (`http/html/`)

```go
r.Get("/badge", html.Page(func(c *ctx.Ctx) (html.Node, error) {
    return html.El("span", html.Attr("class", "badge"), html.Text("Live")), nil
}))
```
