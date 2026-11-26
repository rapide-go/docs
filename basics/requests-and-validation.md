---
title: Requests, Uploads & Validation
description: Read params, headers, bounded JSON payloads, validated FormRequests, and MIME-checked file uploads.
---

# Requests, Uploads & Validation

## Request Context (`http/ctx/`)

```go
id, err := c.ParamInt("id")
slug := c.Param("slug")
page := c.QueryInt("page", 1)
published := c.QueryBool("published", false)
authHdr := c.Header("Authorization")
wantsJSON := c.WantsJSON()   // true for Accept: application/json or XHR (false for Inertia)
isPost := c.IsMethod("POST")
```

## Typed JSON Binding & FormRequest Hooks

`ctx.Bind[T](c)` enforces `ctx.MaxBodyBytes` (default 2 MiB → `413`), rejects trailing JSON smuggling tokens, runs optional FormRequest lifecycle hooks, and executes `validation.Validate(&in)` automatically. Use `ctx.BindStrict[T](c)` to also reject unknown fields.

```go
type CreatePostRequest struct {
    Title string `json:"title" validate:"required,min=3,max=140"`
    Body  string `json:"body" validate:"required,min=10"`
}

// Optional: normalize/trim input before validation (ctx.Preparable)
func (r *CreatePostRequest) PrepareForValidation() {
    r.Title = strings.TrimSpace(r.Title)
    r.Body = strings.TrimSpace(r.Body)
}

// Optional: authorize the request before validation (ctx.Authorizable)
func (r *CreatePostRequest) Authorize(c *ctx.Ctx) error {
    if auth.Guest[models.User](c) {
        return ctx.Forbidden("authentication required")
    }
    return nil
}

// Automatically bound, prepared, authorized & validated via api.PostTyped:
api.PostTyped("/posts", func(c *ctx.Ctx, in CreatePostRequest) (models.Post, error) {
    return createPost(in)
})
```

### Supported Validation Tags
`required`, `email`, `min=N`, `max=N`, `oneof=a b c`, plus custom global rules (`validation.RegisterRule`) and cross-field `validation.Validatable`:

```go
func (r RegisterRequest) Validate() validation.Errors {
    errs := validation.Errors{}
    if r.Password != r.PasswordConfirmation {
        errs.Add("password", "The password confirmation does not match.")
    }
    return errs
}
```

## File Uploads (`http/ctx/upload.go`)

Bounded by `ctx.DefaultMaxUploadBytes` (default 10 MiB) with real MIME sniffing (`http.DetectContentType`):

```go
uf, err := c.SaveFile("avatar", "avatars/user-1.png", "image/png", "image/jpeg")
```
