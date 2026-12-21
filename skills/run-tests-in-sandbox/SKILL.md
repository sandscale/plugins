---
name: run-tests-in-sandbox
description: Run a project's tests, build or linter in a fresh Sandscale sandbox and report the failures. Use when the user asks to run tests, check that a build passes, reproduce a CI failure, or run code they do not want executed on their own computer.
---

# Run tests in a Sandscale sandbox

## When to use it

- The user asks to run the tests, the build or a linter, or to reproduce a CI failure.
- The code is untrusted or generated, or the run would install packages, use much CPU or memory, or leave files behind.
- Quick file reads and edits need no sandbox; do them locally.

## What it costs

Sandscale counts awake vCPU-hours: the sandbox's vCPUs times the hours it runs. A 2 vCPU sandbox that runs for 15 minutes uses 0.5 vCPU-hours. Free includes 100 a month, Pro 1,500, Max 6,000, Team 2,000 per member. Stopping the sandbox ends the count; paused time is free. Disk above the included size (Free 2 GiB, paid plans 10 GiB) also counts, at 1 vCPU-hour per 50 GB-hours.

## Steps

1. Call `sandscale_capabilities` once in the conversation. Note the plan, the startable templates, the largest size, the network modes offered and the hours left.
2. Pick the template from the project files: `builtin:python` for `pyproject.toml` or `requirements.txt`, `builtin:node` for `package.json`, `builtin:go` for `go.mod`, `builtin:rust` for `Cargo.toml`, otherwise `builtin:base`. Use only a template the capabilities list.
3. Choose the network. Tests that only run code use `none` (the default). If dependencies must be downloaded, follow the sandscale:install-deps-safely skill.
4. Call `sandbox_create` with `template_id`, `network` and a `ttl_seconds` that covers the work (1800 is enough for most suites). Keep the sandbox id. Use 2 vCPU unless the build needs more.
5. Send the project with `sandbox_upload_folder` (it skips files `.gitignore` ignores, `.env` files and key files; at most 500 files and 3 MiB). For one or two files use `sandbox_upload_file`. Never upload secrets: use the sandscale:keep-secrets-in-vault skill.
6. Run the install, then the test command, with `sandbox_run` and `workdir` set to the uploaded folder (default `/workspace/project`). A command still running after `wait_sec` answers a `run_id`: call `sandbox_run` again with that `run_id` to keep waiting. A slow suite can run as shards at once in the same sandbox (`sandbox_run` with `commands`, split by package, directory or the runner's own sharding); see the sandscale:batch-runs skill.
7. Read failures without pasting the whole log: `sandbox_output` with the `run_id` and `view: "errors"`, or `view: "search"` with a pattern. For a structured report, `sandbox_output` view `tests` with the `run_id` of a `go test -json` run or the `path` of a JUnit or JSON report (on servers without that view: `sandbox_process` action `tests`).
8. Report the command, the exit code, each failed test with its file, line and message, and the likely cause. Quote only the relevant lines.
9. Call `sandbox_stop` unless the user wants to keep working in the sandbox. Stopping deletes its disk.

The person can run this as /sandscale:test. Everyday mechanics (files, output views, disk): the sandscale:sandbox-basics skill.

## When something is refused

A refusal names a code such as `free_plan_limit`, `concurrency_limit`, `cell_at_capacity` or `payment_method_required`. Tell the user what it means in plain words; do not retry in a loop. On Free, one command may run for at most 300 seconds: split long suites.
