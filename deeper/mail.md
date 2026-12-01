---
title: Mail
description: Explicit mail.Mailer implementations for SMTP, Resend, LogDriver, and Memory.
---

# Mail

`rapide/mail` defines a single `Mailer` interface:

```go
type Mailer interface {
	Send(ctx context.Context, msg Message) error
}
```

## Drivers

- `mail.LogDriver{Logger: logger}` — logs outbound messages in local development
- `mail.NewMemory()` — captures messages in memory for tests
- `mail.NewSMTP(...)` — standard SMTP delivery
- `mail.NewResend(apiKey)` — Resend HTTP API

```go
err := mailer.Send(ctx, mail.Message{
	To:      []string{"ada@example.com"},
	Subject: "Welcome!",
	Text:    "Thanks for joining.",
})
```
