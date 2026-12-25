---
name: snapshots
description: Use to keep a prepared box (dependencies installed, data loaded) and start from it again, or to copy a running box into several for parallel experiments. Uses Sandscale snapshots and fork.
---

# Snapshots and fork

Snapshot: keep a box's `/workspace` and start new boxes from it later. Snapshots are a plan feature (not on Free) and count against the organization's snapshot allowance (the first 10 GB of snapshots and templates is free).
1. `sandscale_call` with `operation: sandbox_snapshot_create` (the box `id`, an optional `label`). It is ready in a few seconds and answers with the snapshot's id and `expires_at` (30 days on): keep the id and say both.
2. Start from it: `sandbox_create` with `snapshot_id` (a start from a snapshot cannot wait in the queue). Only `/workspace` is restored, not memory or processes: start the server again, and check the new box's `network`: say it if you need another. List snapshots with `sandscale_read` and `operation: sandbox_snapshots_list` (`sandbox_instances_snapshots_list` for one box).
3. `snapshot_quota_exceeded`: deleting one (`sandbox_snapshot_delete`) needs the person's approval: name the snapshot and give them the link from the answer.

Fork: copy a running box, memory and disk, into several boxes at once.
1. Prepare one box (install, build, load data).
2. `sandscale_call` with `operation: sandbox_instances_fork` and `count` (16 by default). The parent pauses briefly (well under a second to a few seconds) while it is copied. Each copy is your own box, with the parent's vCPUs, memory and disk.
3. `fork_size_fixed`: a fork cannot change the size. Leave `cpu_count`, `mem_mb` and `disk_mb` out, or start separate boxes.
4. Copies join the parent's private network unless `private_network` is false (the sandscale:private-networks skill). A parent holding Vault values forks only when `vault_env` re-grants exactly its variables.
5. Run one experiment per copy with `sandbox_run`; compare. `sandbox_instances_forks_list` shows the forks and their children.
6. `sandbox_stop` every copy and the original when done.

Dependency caches between boxes: `sandbox_instances_caches_save` and `sandbox_instances_caches_restore`. Data that must outlive boxes and be mounted again: volumes (`sandbox_volumes_create`, then `sandbox_instances_volumes_create` with `id`, `volume_id`, `mount_path` and `mode`). Files outside any box: the sandscale:object-storage skill.
