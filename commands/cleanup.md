---
description: Stop the Sandscale sandboxes started in this conversation
---

List running sandboxes with `sandbox_list`. Stop with `sandbox_stop` each one you started in this conversation. Stopping deletes a sandbox's disk, so do not stop sandboxes the user started elsewhere; list those and ask first.

A refusal or an approval waiting for the person: report it as it is (`sandscale_approval_status` with its `approval_id`). An agent may stop only the sandboxes it may reach; the server decides.

Report which sandboxes were stopped and which are still running. For every running box, not only yours, use /sandscale:stop-all. Workspaces and workstations keep their disks and are not stopped by this command.
