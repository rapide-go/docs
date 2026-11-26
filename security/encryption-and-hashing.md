---
title: Encryption, Signed URLs & Password Hashing
description: AES-256-GCM authenticated encryption, HMAC-SHA256 signed URLs, and OWASP PBKDF2 password hashing.
---

# Encryption & Hashing

## Password Hashing (`hashing/`)

Uses Go's stdlib `crypto/pbkdf2` (PBKDF2-HMAC-SHA256, 210,000 OWASP iterations, bounded iteration check, constant-time comparison):

```go
hashed, err := hash.Make(plainPassword)

if hash.Check(plainPassword, user.PasswordHash) {
    if hash.NeedsRehash(user.PasswordHash) {
        // Transparently upgrade stored hash
        upgraded, _ := hash.Make(plainPassword)
        updatePasswordHash(user.ID, upgraded)
    }
}
```

## Authenticated Encryption (`encryption/`)

AES-256-GCM with random per-message nonces:

```go
key, _ := crypt.GenerateKey()
enc, _ := crypt.NewEncrypter(key)

cipherText, err := enc.Encrypt([]byte("sensitive-secret"))
plainText, err := enc.Decrypt(cipherText)
```

## Signed URLs (`encryption/signed.go`)

```go
signed, err := crypt.SignURL("https://app.test/unsubscribe/42", appKey, 24*time.Hour)
err = crypt.VerifyURL(signed, appKey)
```
