---
description: Run this project's tests in a new Sandscale sandbox and report what fails
argument-hint: "[test command]"
---

Run the current project's tests in a new Sandscale sandbox, following the sandscale:run-tests-in-sandbox skill.

If the user gave a test command ($ARGUMENTS), use it. Otherwise find the usual one from the project files (for example `npm test`, `pytest`, `go test ./...`).

For a slow suite, split it into shards and run them at once in the same sandbox (`sandbox_run` with `commands`), as the sandscale:batch-runs skill says.

Report the command, the passed and failed counts, the exit code and each failed test with its file, line and message, and the vCPU-hours the run used (vCPUs times minutes running, divided by 60). Stop the sandbox at the end unless the user asks to keep it.
