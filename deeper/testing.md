---
title: Testing & Fakes
description: Parallel-safe integration tests with testkit, isolated in-memory SQLite, and FakeMailer.
---

# Testing & Fakes

Because Rapide has zero global state, every test can run with `t.Parallel()` using an isolated `bootstrap.NewApp` or `rapide.NewRouter()`.

```go
func TestAPIRoutesWithIsolatedApp(t *testing.T) {
	t.Parallel()

	cfg := config.AppConfig{
		APIToken: "secret-dev-token",
		DB:       database.Config{Driver: "sqlite", DSN: ":memory:"},
	}
	_, r, err := bootstrap.NewApp(t.Context(), cfg)
	if err != nil {
		t.Fatal(err)
	}

	testkit.New(t, r).Get("/up").AssertOk()
	testkit.New(t, r).
		WithBearerToken("secret-dev-token").
		Get("/api/me").
		AssertOk()
}
```

Use `testkit.NewFakeMailer()` and `testkit.NewClock()` for isolated mail and time assertions.
