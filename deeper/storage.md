---
title: File Storage
description: OS-confined local disk storage (os.Root), in-memory test disks, and zero-dependency S3/R2/MinIO drivers.
---

# File Storage (`filesystem/`)

## Configuration (`.env`)

```env
FILESYSTEM_DISK=local
FILESYSTEM_ROOT=storage/app
S3_BUCKET=my-bucket
S3_REGION=us-east-1
S3_ENDPOINT=
```

## Basic Usage

```go
err := storage.Put("reports/2026.csv", csvBytes)
data, err := storage.Get("reports/2026.csv")
exists := storage.Exists("reports/2026.csv")
err = storage.Delete("reports/2026.csv")

// Target a specific disk:
err = storage.UseDisk("s3").Put("backups/db.sqlite", raw)
```

`storage.Local` uses Go's `os.OpenRoot`, enforcing OS-level confinement against both `../` traversal and symlink escapes.
