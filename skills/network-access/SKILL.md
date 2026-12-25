---
name: network-access
description: Choose a Sandscale box's network (none, allowlist or open web), check whether a host is reachable, add a host to a running box, and handle network refusals. Use when an install, download, API call or clone fails for lack of network, or before starting a box that needs the internet.
---

# Network access for a box

## The three modes (`network` at `sandbox_create`)

- `none` (the default unless the person set another): no network. Right when nothing is downloaded.
- `allowlist` (every plan, Free too): only the hosts of the organization's allowlist, its package registry presets (the `network_presets` tool lists them), within the person's ceiling. Prefer it. To name hosts or presets for one box, start it with `sandscale_call`, `operation: sandbox_create`, and put `network_hosts` and `network_presets` in `args`.
- `full` (open web; Pro and up, where offered): any public host on ports 80 and 443, within the plan's bandwidth, connections and daily bytes. Never mail ports, private or Sandscale addresses, or known-bad destinations. `sandbox_launch_options` (`network.open_web`) says whether it is on now and why not.

Only ports 80 and 443 exist in every mode; another port is refused by the proxy (a 403).

## Check before you guess

- `network_effective` (a read): what this person's boxes may reach and which level set each limit.
- `network_check` (`host`, `port`): would a new box reach it. `network_box_check` (`kind: sandbox`, `id`, `host`): would this box. Both change nothing but run through `sandscale_call`, not `sandscale_read`. A refusal names the level that limits it.
- `network_box`: the box's effective network, including hosts agents added.

## Add a host to a running allowlist box

Call `sandbox_network` with `action: add`, `sandbox_id` and `hosts` (exact names, or a wildcard on a registrable domain). It is in force at once, for this box only, and never changes the box's mode or the organization's policy. Say which host and why. At most 16 hosts per call and 32 per box. Refused for good (tell the person): an IP address, a port, a scheme, an internal or reserved name, a wildcard on a public suffix or a shared cloud domain.

## What only a person changes

The organization's allowlist and presets, open web on or off, and the plan. Never try another route. Give the person the one-line step from the refusal's `next` (`person`, `console`) and what you need, for example "add the `pypi` preset", then retry when they say it is done.

## Refusals and the next step

- `network_not_offered`, `network_not_in_plan`, `public_egress_not_offered`: open web is not offered here. Start with `allowlist`.
- `network_allowlist_empty`, `network_allowlist_closed`: the organization's allowlist has nothing yet. The person adds presets or hosts in the console, or start with `none`.
- `network_not_allowed_by_policy`: the sandbox policy forbids that mode. Read it with `sandbox_policy_get`, tell the person.
- `network_beyond_ceiling`: above the person's ceiling. `network_effective` names the level.
- `egress_daily_cap_reached`: the daily open web byte cap, resets at 00:00 UTC. Use `allowlist` for now.
- `elevation_required`: only a person in their own console session may go beyond their own default. Do not retry.

A package install that fails with `allowlist` and its preset on usually fetches from another host (a release download, for example): name the host and add it. See the sandscale:install-deps-safely skill and the sandscale:untrusted-code skill.
