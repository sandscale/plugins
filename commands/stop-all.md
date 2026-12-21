---
description: Stop every Sandscale sandbox that is running now, after listing them
---

Stop every running Sandscale sandbox of this person.

1. `sandbox_list` with `status: running`. Nothing running: say so and stop here.
2. Show the list (id, template, size, time left) and say that stopping deletes each box's disk. Ask for a yes unless the person already asked for this by name ("stop all").
3. `sandbox_stop` each one. A sandbox the server will not let you stop (it belongs to someone else, or needs an approval): report it as it is, with `sandscale_approval_status` and its `approval_id` when an approval is waiting.
4. `sandbox_list` again with `status: running` and report what stopped and what still runs.

Workspaces and workstations keep their disks and are not touched; list them with `workspace_list` and `workstation_list` if the person asks.
