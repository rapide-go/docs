---
title: Testing & Fakes
description: Fluent HTTP feature testing with testkit, ActingAs, Go 1.27 resp.Decode[T](), FakeMail, and Clock time travel.
---

# Testing & Fakes (`testing/`)

## Fluent HTTP Feature Tests

```go
func TestAPIRoutes(t *testing.T) {
    r := router.New()
    routes.RegisterAPI(r)

    testkit.New(t, r).Get("/api/me").AssertUnauthorized()

    resp := testkit.New(t, r).
        ActingAs(models.User{Name: "Ada", Email: "ada@rapide.test"}).
        Get("/api/me").
        AssertOk().
        AssertJSON(map[string]any{"name": "Ada"})

    user := resp.Decode[models.User]()
    if user.Email != "ada@rapide.test" {
        t.Fatalf("unexpected user: %+v", user)
    }
}
```

## Container-Backed Fakes & Time Travel

```go
// Captures mail.Send(...) in memory and auto-restores on t.Cleanup:
fm := testkit.FakeMail(t)
fm.AssertNothingSent(t)
// ... trigger email ...
fm.AssertSentCount(t, 1)

// Freeze and travel time:
clk := testkit.NewClock()
clk.Freeze(time.Date(2026, 6, 1, 9, 0, 0, 0, time.UTC))
clk.Travel(24 * time.Hour)

// Override config keys cleanly:
restore := config.Fake("app.debug", false)
defer restore()
```
