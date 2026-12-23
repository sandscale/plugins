---
name: long-runs
description: 'Use for jobs that run longer than a few minutes or must keep running: long builds, training, servers, crawlers, watch processes. Runs them in the background in a Sandscale box and follows them.'
---

# Long runs in the background

1. Start the job in the background: `sandbox_process` with `action: start` and `command`. It answers a `process_id` at once.
2. Follow it without holding a call open: `sandbox_output` with `process_id` and `view: logs` (new output), `view: wait` (wait for the end), or `view: port` (wait for a server's port).
3. A plain `sandbox_run` that is still running after `wait_sec` answers a `run_id`: call `sandbox_run` again with it, or read it with `sandbox_output` (`run_id`, `view: tail`).
4. Mind the box's time to live. Answers carry notices such as a session ending soon; extend it with `sandscale_call` and `operation: sandbox_set_timeout` (`timeout_seconds`), within the plan's limit.
5. Stop a process with `sandbox_process` and `action: kill`; stop the box with `sandbox_stop` when the job is done.

`sandscale_inbox` lists boxes ending within the hour and the ones that ended.

## In a workspace

`workspace_exec` also runs a command that a tool call would cut off: it waits up to `wait_sec`, then answers a `run_id` while the command still runs. Call `workspace_exec` again with that `run_id` to wait more. `sandscale_call` with `workspace_run_output` (`run_id`, `view`: `tail`, `head`, `range`, `search`, `errors`) reads its output, also while it runs; `workspace_run_stop` ends it. Only the workspace's owner can read or stop a run.
