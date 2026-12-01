---
title: Localization (i18n)
description: Context-aware locale detection middleware and Translator.
---

# Localization (i18n)

```go
tr := lang.New("en")
tr.LoadMap("en", map[string]string{"welcome": "Welcome, :name!"})
tr.LoadMap("fr", map[string]string{"welcome": "Bienvenue, :name!"})

r.Use(lang.Middleware("en"))
r.Get("/greet", func(w http.ResponseWriter, r *http.Request) error {
	msg := tr.T(r.Context(), "welcome", map[string]any{"name": "Ada"})
	return rapide.Text(w, http.StatusOK, msg)
})
```

`lang.Middleware` inspects `?lang=`, `X-Locale`, and `Accept-Language` and stores the normalized locale in `r.Context()`.
