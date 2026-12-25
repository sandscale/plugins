---
name: workspaces
description: Use when work needs a persistent cloud computer that keeps its disk between sessions (a long project, a dev environment the person also opens). Uses Sandscale workspaces instead of short-lived boxes.
---

# Workspaces: persistent cloud computers

A sandbox is gone when it stops. A workspace keeps its disk; it stops when idle and starts again later.

1. `workspace_list`: the person's workspaces and their status.
2. A stopped one: `workspace_start`, then wait until it runs (`sandscale_read` with `operation: workspace_get`).
3. Run commands in it with `workspace_exec` (`workspace_id`, `command`, `workdir`).
4. None yet: templates with `sandscale_read` and `operation: workspace_templates_list`, then `sandscale_call` with `operation: workspace_create` (`name`, `template_id`).
5. When done for now: `sandscale_call` with `operation: workspace_stop`. Deleting a workspace deletes its disk: only when the person asks.

Use a sandbox for one job, a workspace for ongoing work.

Plan limits: Free has one workspace, which sleeps after 30 minutes idle, with 10 GB of disk; paid plans have as many as the hours allow, with 50 GB of disk each. A running workspace counts vCPU-hours like a box; a stopped one keeps its disk and counts only its storage.
