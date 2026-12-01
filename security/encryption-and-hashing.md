---
title: Encryption & Hashing
description: AES-256-GCM encryption, HMAC-SHA256 signed URLs, and bcrypt password hashing.
---

# Encryption & Hashing

## Hashing (`rapide/hashing`)

```go
hashStr, err := hash.Make(plainPassword)
ok := hash.Check(plainPassword, hashStr)
```

## Encryption & Signed URLs (`rapide/encryption`)

```go
cipherText, err := crypt.EncryptString("secret", appKey)
plainText, err := crypt.DecryptString(cipherText, appKey)

signedURL, err := crypt.SignURL("https://example.com/download/1", appKey, 15*time.Minute)
err = crypt.VerifyURL(signedURL, appKey)
```

Use `middleware.Signed(appKey)` to protect routes that require valid signed URLs.
