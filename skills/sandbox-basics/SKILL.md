---
name: sandbox-basics
description: 'Use for the everyday mechanics of a Sandscale box: start it with the right template, run commands, upload and read files, read output, grow the disk, extend the time, check the inbox and stop it. Start here when no other Sandscale skill fits.'
---

# Sandbox basics

1. `sandscale_capabilities` once: plan, startable templates, sizes, network modes, hours left, regions.
2. Start with `sandbox_create` (`template_id`, `cpu_count`, `mem_mb`, `disk_mb`, `ttl_seconds`, `network`). A name, a snapshot or a queue: `sandscale_call` with `operation: sandbox_create` (`name`, `snapshot_id`, `queue`). Boxes started here run in `us1`; for another region see the sandscale:regions skill.
3. Templates, only those `sandscale_capabilities` lists as startable: `builtin:base` (Python, Node, git, a C compiler), `builtin:python`, `builtin:node`, `builtin:go`, `builtin:rust`, `builtin:java`, `builtin:docker` (Docker Engine and Compose; see the sandscale:builds skill), `builtin:browser` (see the sandscale:browser skill), `builtin:desktop` (see the sandscale:desktop skill), and `builtin:postgres`, `builtin:mysql`, `builtin:redis` (the server starts at boot).
4. Files in: `sandbox_upload_folder`, `sandbox_upload_file`. Files out: `sandbox_download_file`. Look around inside with `sandscale_read` and `operation: sandbox_file_read` (`id`, `path`, `depth`), or `sandbox_file_stat`. Write, rename or remove with `sandscale_call` and `operation: sandbox_file_write`, `sandbox_file_rename` or `sandbox_file_remove`.
5. Run with `sandbox_run` (`command` or `commands`, `workdir`, `env`, `timeout_sec`, `wait_sec`). Still running: call again with its `run_id`.
6. Read output without pasting a whole log: `sandbox_output` with `run_id` and `view`: `errors`, `tail`, `search` (with `pattern`), `tests`, and for a background process `logs`, `wait` or `port`.
7. Disk full: `sandscale_call` with `operation: sandbox_disk_grow` (`id`, `disk_mb`) grows a running box in place. Disk above the included 10 GiB uses plan hours. For Rust, `CARGO_INCREMENTAL=0` keeps `target/` small.
8. More time: `sandscale_call` with `operation: sandbox_set_timeout` (`id`, `timeout_seconds`), within the plan's limit.
9. `sandscale_inbox`: boxes ending within the hour and the ones that ended. `sandbox_list` with `status: running` shows what is up now.
10. `sandbox_stop` every box you started. It deletes the box's disk; save what matters first (`sandbox_download_file`, a snapshot, see the sandscale:snapshots skill).

## Start from a repository

`sandbox_create` takes `repo` and optionally `ref` (branch, tag or commit). The server clones the repository into `/workspace/<name>`; no token enters the box. The built-in templates start warm where boxes are kept ahead; the answer says whether the start was warm or cold.
`repo` is `owner/name` (GitLab: the project path) or the https address of a repository on github.com or gitlab.com. A public repository needs no connection; it is cloned read only. A private repository, and pushing, need a source connection that reaches it (`sandscale_read` with `operation: sandbox_sources_list` shows what is connected; a person adds one in the Sandscale console under Sandboxes > Sources, an agent cannot). `repository_not_covered` means the repository is not public and no connection reaches it: do not retry, tell the person. If the console says one-click GitHub connect is not set up, offer a public repository, GitLab with a project token, or uploading the project.

## Starting with a name, a queue or a pinned image

`sandbox_create` also takes `name` and `labels` (to find the box again), `metadata` (for example a project id), `queue: true` to wait in the start queue for room instead of being refused (with `priority`), `snapshot_id` to start from a snapshot, and `image` pinned by digest. A refusal carries `next`: read it and do what it says; do not retry the same call.

Network choices and refusals: the sandscale:network-access skill. Hours left and activity: the sandscale:compute-usage skill. A refusal code you do not know: the sandscale:when-refused skill.
