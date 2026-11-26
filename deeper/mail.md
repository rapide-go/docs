---
title: Mail
description: Send transactional text, HTML, and attachment emails via SMTP, Resend, or Log drivers.
---

# Mail (`mail/`)

## Configuration (`.env`)

```env
MAIL_MAILER=log    # "log", "smtp", or "resend"
MAIL_HOST=127.0.0.1
MAIL_PORT=1025
MAIL_FROM_ADDRESS=hello@rapide.test
RESEND_API_KEY=
```

## Sending & Queuing Mail

```go
msg := *mail.NewMessage().
    SetFrom("hello@rapide.test").
    AddTo("ada@rapide.test").
    SetSubject("Welcome to Rapide").
    SetText("Thanks for joining!").
    SetHTML("<h1>Thanks for joining!</h1>")

// Deliver immediately:
err := mail.Send(ctx, msg)

// Or dispatch onto the background queue:
err = mail.Queue(msg)
```

SMTP automatically blocks CRLF header and envelope injection.
