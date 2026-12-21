---
name: snapshots
description: Use to keep a prepared box (dependencies installed, data loaded) and start from it again, or to copy a running box into several for parallel experiments. Uses Sandscale snapshots and fork.
---

# Snapshots and fork

Snapshot: keep a box's `/workspace` and start new boxes from it later.
1. `sandscale_call` with `operation: sandbox_snapshot_create` (the box `id`, an optional `label`).
2. Later: `sandscale_call` with `operation: sandbox_create` and `snapshot_id`. List them with `sandscale_read` and `operation: sandbox_snapshots_list`.

Fork: copy a running box, memory and disk, into several boxes at once.
1. Prepare one box (install, build, load data).
2. `sandscale_call` with `operation: sandbox_instances_fork` and `count`. Each copy is your own box.
3. Run one experiment per copy with `sandbox_run`; compare the results.
4. `sandbox_stop` every copy and the original when done.

Dependency caches between boxes: `sandbox_instances_caches_save` and `sandbox_instances_caches_restore`. Data that must outlive boxes and be mounted again: volumes (`sandbox_volumes_create`, then `sandbox_instances_volumes_create` with `id`, `volume_id`, `mount_path` and `mode`). Files outside any box: the sandscale:object-storage skill.
