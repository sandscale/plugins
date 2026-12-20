---
name: fork-and-try
description: Try several approaches at once by forking a prepared Sandscale sandbox into copies and running one change in each. Use when the user wants to compare fixes, dependency versions, flags or configurations side by side, or to experiment without losing a working state.
---

# Fork a sandbox and try approaches in parallel

## When to use it

- Two or more candidate fixes, versions or settings should be compared on the same starting point.
- Setup (install, build, seed data) is slow and should be done once.
- For one approach, use the sandscale:run-tests-in-sandbox skill instead.

## What it costs

Every child is a sandbox of its own and counts awake vCPU-hours while it runs: a 2 vCPU parent with 2 children for 10 minutes uses 3 x 2 x 1/6 = 1 vCPU-hour. Every child also counts toward the boxes running at once (Free 3, Pro 30, Max 60), so on Free a parent can have at most 2 children. Stop the children as soon as you have the results.

## Steps

1. Prepare one sandbox (see the sandscale:run-tests-in-sandbox skill): create it, upload the project, install, and run the baseline command once so you know it works.
2. Check the room with `sandscale_capabilities`: boxes running now and the plan's maximum. Pick a child count that fits.
3. Fork with `sandscale_call`, operation `sandbox_instances_fork`, args `{ "id": "<parent id>", "count": <children> }`. If the parent was started with Vault values, pass the same `vault_env` entries again in the args; children do not get them otherwise. The parent pauses for about a second while it is copied.
4. Read the fork with `sandscale_read`, operation `sandbox_forks_get`, args `{ "forkId": "<fork id>" }`, until every child has an id and is running. (On servers without `sandscale_read`, use `sandscale_call` for this read.)
5. In each child, apply one change with `sandbox_upload_file` or `sandbox_run`, then run the same test command. Keep a short table: child id, change, exit code, failed tests.
6. Report which approach passed, with the diff of that change only, and recommend one.
7. Stop every child with `sandbox_stop`, and the parent unless the user wants to keep it. If the user wants the change kept, write it back to their project or open a pull request with the sandscale:use-git-connection skill.

## When something is refused

A fork refused for concurrency or the plan's limits: say so and offer to run the approaches one after another in the same sandbox instead.
