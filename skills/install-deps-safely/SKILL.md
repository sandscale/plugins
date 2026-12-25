---
name: install-deps-safely
description: Install dependencies in a Sandscale sandbox with the narrowest network that works, using the organization's package registry presets. Use when a build or test needs npm, pip, Go modules, crates, Maven, RubyGems, Composer, NuGet or apt packages, or an install fails for lack of network.
---

# Install dependencies with the narrowest network

## When to use it

- A build or test must download packages.
- An install failed with a network or DNS error inside a sandbox.
- The user wants dependencies installed somewhere other than their laptop.

## What it costs

The install runs in a normal sandbox: awake vCPU-hours for the time it runs (a 2 vCPU sandbox for 5 minutes is about 0.17 vCPU-hours). The network modes cost nothing extra. Packages fill the sandbox disk; disk above the included size (Free 2 GiB, paid plans 10 GiB) counts at 1 vCPU-hour per 50 GB-hours.

## Steps

1. Read the network modes offered to this user from `sandscale_capabilities`:
   - `none`: no network. Right when nothing must be downloaded, or when dependencies are uploaded with the project (a vendored folder).
   - `allowlist`: only the hosts the organization allows plus the package registry presets it turned on. Anything else is refused.
   - `full`: web access on ports 80 and 443. Offered only where the plan and region allow it; if the capabilities do not list it, it is not available.
2. Prefer `allowlist`. Start with `sandbox_create` and `network: "allowlist"`.
3. Read the organization's rules with `sandscale_read`, operation `sandbox_policy_get` (on servers without `sandscale_read`, use `sandscale_call`). `egress_presets` lists the registries that are on (`npm`, `pypi`, `go`, `crates`, `maven`, `rubygems`, `packagist`, `nuget`, `apt`) and `egress_allowlist` the extra hosts.
4. If the preset the project needs is on, run the install with `sandbox_run`, using the lockfile so exactly the declared versions are fetched: `npm ci`, `pip install -r requirements.txt` with pinned versions, `go mod download`, `cargo fetch --locked`.
5. If the preset is missing, tell the user which one and why. The organization's allowlist and presets are the person's to change in the console; follow the refusal's `next`. For this one box you may add a host yourself (the sandscale:network-access skill).
6. Never put registry tokens in commands or files. A private registry needs a token from Vault: follow the sandscale:keep-secrets-in-vault skill.

## When something is refused

`network_not_offered` or `public_egress_not_offered` means the plan or region does not offer that mode. Say so plainly and fall back to `allowlist` or to uploading the dependencies. A failed install with `allowlist` and the preset on usually means the package comes from a host outside the registry (a GitHub download, for example): name the host to the user. A refused connection also shows in the answer's notices (`egress_denied`), naming the host and port.
Add the host to this box yourself: `sandbox_network` with `action: add`, `sandbox_id` and `hosts`. It is in force at once, for this box only; say which host you added and why. The organization's own allowlist stays the person's to change. A host the server refuses to add (an IP address, a private name) is refused for good: tell the person.
To reach a server running in a sandbox, see the sandscale:live-preview-port skill.
