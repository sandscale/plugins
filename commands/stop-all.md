---
description: Stop every Sandscale sandbox that is running now, after listing them
---

Stop every running Sandscale sandbox of this person.

1. `sandbox_list` with `status: running`. Nothing running: say so and stop here.
2. Show the list (id, template, size, time left) and say that stopping deletes each box's disk. Ask for a yes unless the person already asked for this by name ("stop all").
3. `sandbox_stop` each one. A sandbox the server will not let you stop (it belongs to someone else, or needs an approval): report it as it is. When an approval is waiting, give the person its `approval_id` and the console link from the answer; read it with `sandscale_read`, `operation: me_agent_approvals_get`, `args` `{ "id": "<approval_id>" }`. The person has 24 hours to approve; once approved, call `sandbox_stop` again with the same arguments and `approval_id` within 15 minutes.
4. `sandbox_list` again with `status: running` and report what stopped and what still runs.

Workspaces and workstations keep their disks and are not touched; list them with `workspace_list` and `workstation_list` if the person asks.
