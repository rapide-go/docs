---
title: Configuration
description: Stateless, struct-tagged configuration loading with config.Load[T].
---

# Configuration

Rapide uses pure Go structs with `env` and `default` struct tags—no global `map[string]any` repository or dot-notation string lookups.

## Defining Configuration

```go
type AppConfig struct {
	Name     string `env:"APP_NAME" default:"Rapide"`
	Env      string `env:"APP_ENV" default:"local"`
	Debug    bool   `env:"APP_DEBUG" default:"true"`
	Server   rapide.ServerConfig
	DB       database.Config
	Log      applog.Config
	Session  session.Config
}
```

Nested structs are populated recursively.

## Loading Configuration

```go
cfg, err := config.Load[AppConfig](config.WithEnvFile(".env"))
if err != nil {
	log.Fatal(err)
}
```

- Real environment variables always take precedence over `.env` values.
- Missing `.env` files are silently ignored so production deployments can rely purely on environment variables.
- Supported field types: `string`, `bool`, `int*`, `uint*`, `float*`, `time.Duration`, and `[]string` (comma-separated).

## Parallel-Safe Testing

Use `config.WithLookup` in tests to inject environment values without mutating process-wide `os.Setenv`:

```go
cfg, err := config.Load[AppConfig](config.WithLookup(func(k string) (string, bool) {
	v, ok := testEnv[k]
	return v, ok
}))
```
