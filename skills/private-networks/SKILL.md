---
name: private-networks
description: 'Let several Sandscale boxes reach each other by name on a private network (a database box and an app box, an API and its tests): start them together, join or leave, offer services, read the network. Use when one box must call a server running in another.'
---

# Private networks: boxes that talk to each other

A private network joins your own boxes (or one project's, when `metadata.project_id` is set and the organization allows project networks). A box reaches another's service as `<service>.<scope>.internal` (for example `http://api.me.internal:8080`), a loopback address inside the box. There is no internet path; the box's own `network` mode is separate.

## Cost and rules

The boxes count vCPU-hours as usual. A private network exists only where the plan includes it and the organization turned private networking on. All boxes of a network run on one host, so a start can wait in the queue when that host is full.

## Steps

1. Start each box with `sandscale_call`, `operation: sandbox_create`, and in `args` `private_network: true` and `services`, a list of `{ name, port }` the box offers (name: lowercase letters, digits, hyphens, 1 to 32; port 80, 443 or 1024 to 65535 except 4873 to 4875; the server must listen on 127.0.0.1 or all addresses). At most 16 services per box.
2. A running box joins with `sandbox_private_network_join` (`id`), only if it runs on the network's host; else start a new one with `private_network`. It may set services before joining: `sandbox_services_set` (`id`, `services`) replaces the list at once.
3. Read what a box sees: `sandbox_services` (`id`) lists its own services and the names, addresses and ports it reaches now. Use those names from code in the box.
4. The whole picture: `sandbox_private_networks` (members, services, today's traffic) or `sandbox_private_network_get` with `networkId` (`p:<project id>` or `u:<person id>`).
5. A box leaves with `sandbox_private_network_leave` (`id`): it loses the other names and they lose its services at once. Ask the person first. Stopping a box ends its membership.
6. A fork joins its parent's network by default; `private_network: false` on `sandbox_instances_fork` keeps the children out.

## Refusals and the next step

- `private_network_not_in_plan`: the plan has no private networks. Tell the person; do not work around it.
- `private_network_off`: the organization turned it off, or an administrator closed the network, or the project's rules do not allow it. Say so; only an administrator changes it.
- `private_network_other_worker`: the box is on another host. Start a new box with `private_network: true`.

An agent starts and joins only its own person's boxes. Keep real data out of the boxes: a database box is for test data.
