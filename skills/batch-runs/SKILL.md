---
name: batch-runs
description: Run many commands or many sandboxes at once on Sandscale, such as test shards, a parameter sweep or a script against many inputs, and collect every result. Use when the user wants work split across shards, a matrix of versions, or the same job run many times in parallel.
---

# Run batches on Sandscale

## When to use it

- Test shards or many independent commands that can run side by side.
- A sweep over versions, inputs or settings.
- One run is enough: use the sandscale:run-tests-in-sandbox skill instead.

There are two kinds of batch. Pick the smaller one that fits:

- **Commands in one sandbox** (up to 64): shards that share one install. Cheapest.
- **Many sandboxes** (up to 500): each run needs a clean machine of its own.

## What it costs

Awake vCPU-hours add up across sandboxes: 20 sandboxes of 1 vCPU for 6 minutes each use 2 vCPU-hours. Commands in one sandbox share its vCPUs, so they cost only that sandbox's time. Many-sandbox batches are also held to the boxes running at once (Free 3, Pro 30, Max 60); the rest wait in the start queue. Before a large batch, tell the user the estimate and the hours left (`sandscale_capabilities`).

## Commands in one sandbox

1. Prepare one sandbox (see the sandscale:run-tests-in-sandbox skill). Split a test suite into shards by package, directory or the runner's own sharding. The sandbox runs about two commands per vCPU at a time (at most 16).
2. Call `sandscale_call` with operation `sandbox_instances_exec_batch_create` and args such as `{ "id": "<sandbox id>", "commands": [{ "name": "shard-1", "command": ["pytest", "tests/a"] }, { "name": "shard-2", "command": ["pytest", "tests/b"] }], "max_parallel": 4, "workdir": "/workspace/project", "timeout_sec": 600 }`. With `wait` (the default) the answer lists every command's exit code, output and `run_id` in order; add `fail_fast: true` to stop starting commands after a failure.
3. Read a failing command's output with `sandbox_output` and its `run_id` (`view: "errors"` or `"tail"`). A batch started with `wait: false` is read with `sandscale_read`, operation `sandbox_instances_exec_batch_get`.
   `sandbox_run` also takes `commands` (up to 64 shell lines) for a quick batch; if it answers `rate_limited`, use the operation above.
4. Report a table of command, exit code and the failing lines only. Stop the sandbox.

For more parallelism with one install, fork the prepared sandbox and run one shard per child (the sandscale:fork-and-try skill).

## Many sandboxes

1. Confirm the count and the estimate with the user.
2. Call `sandscale_call` with operation `sandbox_batches_create`, args such as `{ "count": 10, "template_id": "builtin:python", "cpu_count": 1, "ttl_seconds": 900, "name": "<run-unique name>", "command": ["python", "-c", "print(1)"] }`.
3. Follow it with `sandscale_read`, operation `sandbox_batches_get`, args `{ "batchID": "<batch id>" }`, until every start is `started` or `failed`.
4. Run each sandbox's work with `sandbox_run` (or `sandbox_upload_file` first), collect the results, and stop every sandbox with `sandbox_stop`. Check with `sandbox_list` that none of the batch is still running.

## Many boxes in one call

- `sandbox_create_many`: `count` and the start fields; with a `command` it runs it in each box that started. `wait_sec` bounds the wait; call again with its `batch_ids` to keep waiting.
- `sandbox_fanout`: one `command` on many boxes (`sandbox_ids`), or up to 64 `runs`, each a box and its command. One row per box: exit code, the end of each stream or that box's refusal.
- `sandbox_wait_runs`: `run_ids` and `mode` (`all` or `any`); the server waits, you do not poll.
- `sandbox_test_shards`: a prepared box (`sandbox_id`), `shards` (2 to 16), `runner` (`go`, `pytest`, `jest` or `custom`) and optional `tests`. It forks, runs one shard per fork and answers pass or fail per shard with the failing tests; the forks end when every shard ended.

Use these instead of the steps above whenever they are offered.

## When something is refused

`concurrency_limit`, `fair_share_limit` or `cell_at_capacity` mean the rest wait in the queue; `spend_cap_reached` means a spend cap stopped new boxes. Tell the user; do not resubmit the batch.
