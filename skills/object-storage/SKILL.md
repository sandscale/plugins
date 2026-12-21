---
name: object-storage
description: Use when files must outlive a sandbox or be shared between sandboxes, such as build outputs, datasets or backups, and the person has Sandscale object storage (S3-compatible buckets).
---

# Object storage buckets

Buckets are S3-compatible, belong to the organization and live in one region (none in `eu1` yet). A box's own disk is deleted when it stops; a bucket is not.

1. List: `sandscale_read` with `operation: storage_buckets_list`. One bucket's settings and size: `operation: storage_bucket_describe` with `Name`.
2. Create, after asking the person: `sandscale_call` with `operation: storage_bucket_create` and `Name` (`Versioning: "Enabled"` keeps old versions). Deleting a bucket is the person's to do in the console.
3. A box reaches a bucket with an access key. The person makes the key; it goes to the box through Vault, never through the chat, a command or a file: follow the sandscale:keep-secrets-in-vault skill, with `vault_env` entries for the key id and the secret.
4. Then use any S3 client in the box (`aws s3 cp`, `rclone`, the SDKs) with the endpoint from `sandscale_read` and `operation: objects_describe_objects_service`. The box needs `network: allowlist` with that host allowed.
5. Small results: `sandbox_download_file` is enough. State that must survive and be mounted again: see volumes in the sandscale:snapshots skill.

When the server says object storage is not offered in this region or plan, tell the person and stop.
