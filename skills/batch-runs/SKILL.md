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

Awake vCPU-hours add up across sandboxes: 20 sandboxes of 1 vCPU for 6 minutes each use 20 x 1 x 0.1 = 2 vCPU-hours. Commands in one sandbox share its vCPUs, so they cost only that sandbox's time. Many-sandbox batches are also held to the boxes running at once (Free 3, Pro 30, Max 60); the rest wait in the start queue. Before a large batch, tell the user the estimate and check the hours left in `sandscale_capabilities`.

## Commands in one sandbox

1. Prepare one sandbox (see the sandscale:run-tests-in-sandbox skill). Split a test suite into shards by package, directory or the runner's own sharding (`jest --shard=1/4`, `go test` with a list of packages). The sandbox runs about two commands per vCPU at a time (at most 16).
2. Call `sandscale_call` with operation `sandbox_instances_exec_batch_create` and args such as `{ "id": "<sandbox id>", "commands": [{ "name": "shard-1", "command": ["pytest", "tests/a"] }, { "name": "shard-2", "command": ["pytest", "tests/b"] }], "max_parallel": 4, "workdir": "/workspace/project", "timeout_sec": 600 }`. Each item is an object with a `command` list (argv) and a unique `name`. With `wait` (the default) the answer lists every command's exit code, output and `run_id` in order; add `fail_fast: true` to stop starting commands after a failure.
3. Read a failing command's output with `sandbox_output` and its `run_id` (`view: "errors"` or `"tail"`). A batch started with `wait: false` is read with `sandscale_read`, operation `sandbox_instances_exec_batch_get` (on servers without `sandscale_read`, use `sandscale_call`).
   `sandbox_run` also takes `commands` (up to 64 shell lines) for a quick batch; if it answers `rate_limited`, use the operation above.
4. Report a table of command, exit code and the failing lines only. Stop the sandbox.

For more parallelism than one sandbox gives while keeping one install, fork the prepared sandbox and run one shard per child (see the sandscale:fork-and-try skill).

## Many sandboxes

1. Confirm the count and the estimate with the user.
2. Call `sandscale_call` with operation `sandbox_batches_create`, args such as `{ "count": 10, "template_id": "builtin:python", "cpu_count": 1, "ttl_seconds": 900, "name": "<run-unique name>", "command": ["python", "-c", "print(1)"] }`.
3. Follow it with `sandscale_read`, operation `sandbox_batches_get`, args `{ "batchID": "<batch id>" }` (on servers without `sandscale_read`, use `sandscale_call`), until every start is `started` or `failed`. Some starts may wait in the start queue for a few seconds.
4. Run each sandbox's work with `sandbox_run` (or `sandbox_upload_file` first), collect the results, and stop every sandbox with `sandbox_stop`. Check with `sandbox_list` that none of the batch is still running.


## When something is refused

`concurrency_limit`, `fair_share_limit` or `cell_at_capacity` mean the rest wait in the queue; `spend_cap_reached` means a spend cap stopped new boxes. Tell the user; do not resubmit the batch.
