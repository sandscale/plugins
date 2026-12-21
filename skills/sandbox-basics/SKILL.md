---
name: sandbox-basics
description: 'Use for the everyday mechanics of a Sandscale box: start it with the right template, run commands, upload and read files, read output, grow the disk, extend the time, check the inbox and stop it. Start here when no other Sandscale skill fits.'
---

# Sandbox basics

1. `sandscale_capabilities` once: plan, startable templates, sizes, network modes, hours left, regions.
2. Start with `sandbox_create` (`template_id`, `cpu_count`, `mem_mb`, `disk_mb`, `ttl_seconds`, `network`). A name, a snapshot, a queue or a region: `sandscale_call` with `operation: sandbox_create` (`name`, `snapshot_id`, `queue`, `region`).
3. Templates, only those `sandscale_capabilities` lists as startable: `builtin:base` (Python, Node, git, a C compiler), `builtin:python`, `builtin:node`, `builtin:go`, `builtin:rust`, `builtin:java`, `builtin:docker` (Docker Engine and Compose; see the sandscale:builds skill), `builtin:browser` (see the sandscale:browser skill), `builtin:desktop` (see the sandscale:desktop skill), and `builtin:postgres`, `builtin:mysql`, `builtin:redis` (the server starts at boot).
4. Files in: `sandbox_upload_folder`, `sandbox_upload_file`. Files out: `sandbox_download_file`. Look around inside with `sandscale_read` and `operation: sandbox_file_read` (`id`, `path`, `depth`), or `sandbox_file_stat`. Write, rename or remove with `sandscale_call` and `operation: sandbox_file_write`, `sandbox_file_rename` or `sandbox_file_remove`.
5. Run with `sandbox_run` (`command` or `commands`, `workdir`, `env`, `timeout_sec`, `wait_sec`). Still running: call again with its `run_id`.
6. Read output without pasting a whole log: `sandbox_output` with `run_id` and `view`: `errors`, `tail`, `search` (with `pattern`), `tests`, and for a background process `logs`, `wait` or `port`.
7. Disk full: `sandscale_call` with `operation: sandbox_disk_grow` (`id`, `disk_mb`) grows a running box in place. Disk above the included 10 GiB uses plan hours. For Rust, `CARGO_INCREMENTAL=0` keeps `target/` small.
8. More time: `sandscale_call` with `operation: sandbox_set_timeout` (`id`, `timeout_seconds`), within the plan's limit.
9. `sandscale_inbox`: boxes ending within the hour and the ones that ended. `sandbox_list` with `status: running` shows what is up now.
10. `sandbox_stop` every box you started. It deletes the box's disk; save what matters first (`sandbox_download_file`, a snapshot, see the sandscale:snapshots skill).
