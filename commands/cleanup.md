---
description: Stop the Sandscale sandboxes started in this conversation
---

List running sandboxes with `sandbox_list`. Stop with `sandbox_stop` each one you started in this conversation. Stopping deletes a sandbox's disk, so do not stop sandboxes the user started elsewhere; list those and ask first.

A refusal or an approval waiting for the person: report it as it is, with the `approval_id` and the console link from the answer. Read the approval with `sandscale_read`, `operation: me_agent_approvals_get`, `args` `{ "id": "<approval_id>" }`. The person has 24 hours to approve; once approved, call `sandbox_stop` again with the same arguments and `approval_id` within 15 minutes. An agent may stop only the sandboxes it may reach; the server decides.

Report which sandboxes were stopped and which are still running. For every running box, not only yours, use /sandscale:stop-all. Workspaces and workstations keep their disks and are not stopped by this command.
