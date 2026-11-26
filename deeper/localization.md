---
title: Localization (i18n)
description: Multi-locale JSON dictionaries, parameter interpolation, pluralization, and automatic locale detection middleware.
---

# Localization (`lang/`)

## Loading Dictionaries

Override `lang.Provider` in `bootstrap/providers.go` to load `<locale>.json` files from an `embed.FS`:

```go
lang.Provider{
    FS:  resources.LangFS,
    Dir: "lang",
}
```

## Translating & Pluralizing

`middleware.WebDefaults(...)` automatically attaches `lang.Middleware("")`, detecting locale from `?lang=`, `X-Locale`, or `Accept-Language` (falling back to `app.locale`):

```go
// :param interpolation:
msg := lang.T(c, "welcome", map[string]any{"name": "Ada"})

// Pluralization ("no apples|one apple|:count apples"):
label := lang.Default().Choice(lang.Locale(c), "apples", 5) // "5 apples"
```
