---
title: Controllers
description: Organize HTTP handlers into clean pointer-receiver controllers with zero manual instantiation in route files.
---

# Controllers

Generate a controller with the Artisan CLI:

```bash
rapide make:controller Post
```

## Controller Convention

Controllers use pointer receivers (`ctrl *PostController`) and export a package-level default instance (`var Post = &PostController{}`) so routes never need `NewPostController()` boilerplate:

```go
package controllers

import (
    "github.com/rapide-go/rapide/database/query"
    "github.com/rapide-go/rapide/http/ctx"
    "starter/app/models"
)

var Post = &PostController{}

type PostController struct{}

func (ctrl *PostController) Index(c *ctx.Ctx) ([]models.Post, error) {
    return query.Query[models.Post]().Latest().Get()
}

func (ctrl *PostController) Show(c *ctx.Ctx) (models.Post, error) {
    id, err := c.ParamInt("id")
    if err != nil {
        return models.Post{}, err
    }
    return query.Query[models.Post]().FindOrFail(id)
}
```

Register directly in `routes/api.go` or `routes/web.go`:

```go
api.GetTyped("/posts", controllers.Post.Index).SetName("posts.index")
api.GetTyped("/posts/{id}", controllers.Post.Show).SetName("posts.show")
```
