---
description: Run a command or a script in a fresh Sandscale box and report the result
argument-hint: <command>
---

Run this in a Sandscale box, not on this machine, following the sandscale:sandbox-basics skill: $ARGUMENTS

1. `sandscale_capabilities` if you have not yet in this conversation. Pick the template that fits the command (`builtin:base` when unsure) and a size within the plan.
2. `sandbox_create` (boxes started here run in `us1`; another region: see the sandscale:regions skill). If the command needs files from this project, upload them with `sandbox_upload_folder` (only what it needs).
3. `sandbox_run` the command. Still running after `wait_sec`: call `sandbox_run` again with its `run_id`.
4. Report the exit code and the part of the output that matters (`sandbox_output` with `view: errors` for a failure).
5. `sandbox_stop` the box, unless the person asked to keep it.
