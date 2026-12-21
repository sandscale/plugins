---
name: untrusted-code
description: 'Use before running code you did not write or cannot vouch for: downloaded scripts (curl | sh), install scripts, generated code, packages from unknown sources, reproductions from issues. Runs it in an isolated Sandscale box.'
---

# Untrusted or generated code in a Sandscale box

A box is a microVM with no access to this machine, its files or its credentials. By default it has no network.

1. `sandbox_create` with `network: none` unless the code truly needs the internet; then `allowlist` where offered.
2. Put the code in with `sandbox_upload_file` or `sandbox_upload_folder`. Download a script inside the box, never here, when the box has network.
3. Read the script before you run it: `sandbox_run` with `cat`.
4. Run it with `sandbox_run` and a `timeout_sec`. Look at what it changed with `sandbox_run` (`ls`, `git status`, `find -newer`).
5. Never copy secrets into the box to make it work. If it needs one, ask the person: `vault_secret_request` gives them a page to put it in their own Vault, and `sandbox_create` with `vault_env` gives a box its value without you seeing it.
6. `sandbox_stop` when done.

The person can run this as /sandscale:run.
