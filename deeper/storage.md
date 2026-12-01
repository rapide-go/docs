---
title: File Storage
description: OS-confined local storage (os.Root) and S3/MinIO/R2 drivers via storage.Disk.
---

# File Storage

`rapide/filesystem` exposes a minimal `storage.Disk` interface (`Put`, `Get`, `Exists`, `Delete`) with explicit constructors:

```go
// Local filesystem confined with Go 1.24+ os.Root (prevents ../ and symlink escapes)
disk := storage.NewLocal("storage/app")

// In-memory disk for tests
mem := storage.NewMemory()

// S3 / MinIO / R2
s3 := storage.NewS3(storage.S3Config{...})
```

```go
if err := disk.Put("avatars/1.png", bytes); err != nil {
	return err
}
data, err := disk.Get("avatars/1.png")
```
