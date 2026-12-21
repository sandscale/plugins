---
name: builds
description: Use before a full build or a dependency install (npm, pip, cargo, go, apt, brew, Maven, Gradle, make -j) that is heavy for this machine or would change it. Runs the build in a Sandscale box instead.
---

# Builds and installs in a Sandscale box

Use a box when the build is slow here, needs more CPU or memory than this machine should give, or installs packages you do not want on it.

1. `sandscale_capabilities` once: sizes, templates (`builtin:base`, `builtin:node`, `builtin:python`, `builtin:go`, `builtin:docker`) and the network modes your plan offers.
2. `sandbox_create` with `template_id`, `cpu_count` and `mem_mb` for the job, and `network: allowlist` when it needs package registries.
3. `sandbox_upload_folder` with the project (`dir` and `files`, or `archive_base64`; up to 500 files and 3 MiB). A larger repository: clone it in the box with git through the person's source connection (`sandbox_instances_git_repositories_create`, through `sandscale_call`).
4. `sandbox_run` the install and the build. Still running after `wait_sec`: call `sandbox_run` again with its `run_id`. A failure: `sandbox_output` with `view: errors`.
5. Bring results back with `sandbox_download_file`, then `sandbox_stop`.

Installs repeat often: save the dependency cache once with `sandbox_instances_caches_save` (`ecosystem` npm, pip, cargo or gomod) and restore it in later boxes with `sandbox_instances_caches_restore`.

For a long build, see the sandscale:long-runs skill. For a job that owns one box from start to end, use the sandscale-runner subagent.
