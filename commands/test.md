---
description: Run this project's tests in a new Sandscale sandbox and report what fails
argument-hint: "[test command]"
---

Run the current project's tests in a new Sandscale sandbox, following the `run-tests-in-sandbox` skill.

If the user gave a test command ($ARGUMENTS), use it. Otherwise find the usual one from the project files (for example `npm test`, `pytest`, `go test ./...`).

Report the command, the exit code and each failed test with its file, line and message, and the vCPU-hours the run used (vCPUs times minutes running, divided by 60). Stop the sandbox at the end unless the user asks to keep it.
