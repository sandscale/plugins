---
name: keep-secrets-in-vault
description: Give a Sandscale sandbox an API key, token or password without the value passing through the conversation, using Sandscale Vault. Use when a script, test or install needs a credential, when the user offers to paste a secret, or when a command fails for a missing key.
---

# Keep secrets in Sandscale Vault

## When to use it

- A program in a sandbox needs an API key, token or password.
- The user is about to paste a secret into the chat.
- A command failed because a credential is missing.

## What it costs

Storing a secret costs no plan hours. Vault limits per plan: Free 1 store and up to 50 secrets, Pro up to 500, Team unlimited. The sandbox that uses the secret counts awake vCPU-hours as usual.

## Steps

1. If the user starts to paste a secret into the chat, ask them not to and use the steps below instead. Never print, echo or log a secret's value.
2. To see which secrets exist, `sandscale_read` with `operation: vault_secret_names_list` and `args` `{ "mount": "secret", "path": "" }` (`secret` is every organization's default store; `sandscale_read` with `operation: vault_mounts_list` names the others): names only. To ask for one, call `vault_secret_request` with a `path` that names the secret (for example `myapp/openai`), the `key` if it is not `value`, and a short `purpose` the user will see.
   - `stored`: the secret already exists; use it.
   - `pending`: give the user the link from the answer and ask them to paste the value on that Sandscale page (not in the chat). The link works once, for 10 minutes. Then call `vault_secret_request` again with the same path; it answers `stored` with the version.
3. Start the sandbox with `sandbox_create` and one `vault_env` entry per secret: `name` is the environment variable the program reads, `path` is the mount, then `data`, then the secret's path (for the example, `secret/data/myapp/openai`), and `field` is the key (`value` by default). The answer to `vault_secret_request` names this entry.
4. Run the program with `sandbox_run`; it reads the variable from its environment.
5. If the start is refused with `vault_env_refused`, read its message and tell the user plainly:
   - the secret does not exist or they may not read it: name the path; do not guess other paths;
   - "requires a second person" (the organization's Vault setting, on by default for Enterprise): an administrator other than the user must grant `inject` on that path in the Sandscale console under Vault, Policies. Do not try to work around it.

## What you can and cannot see

Every Sandscale tool returns secret names, keys and versions only. No tool returns a value, and the value reaches only the sandbox's environment, never the start's answer, a log or the audit log.
