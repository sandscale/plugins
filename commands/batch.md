---
description: Run test shards or a sweep as a Sandscale batch and collect every result
argument-hint: "[what to run]"
---

Run what the user describes ($ARGUMENTS) as a batch, following the sandscale:batch-runs skill.

Prefer commands in one sandbox; use many sandboxes only when each run needs a clean machine. Before starting, tell the user the number of sandboxes and an estimate in vCPU-hours, and wait for a yes when it is more than 5 sandboxes. Report a table of each run and its result, then stop every sandbox you started.
