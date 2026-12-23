---
name: regions
description: Use when the person names a region, wants their work kept in Europe or the United States, or a start is refused for the region. Covers us1 (the default) and eu1, what this MCP server can and cannot do for eu1 and what eu1 does not offer yet.
---

# Regions

- This MCP server runs boxes in `us1` only. `sandscale_capabilities` lists every region and whether this server can start boxes in it (`startable_here`); `sandscale_read` with `operation: regions_list` shows them too.
- A call that names another region (`region: "eu1"`, also in `sandbox_create` and `sandbox_create_many`) is refused with `region_unavailable` and nothing is done. Do not retry it with another spelling. The refusal's `next` and the capabilities say how to reach the region: the `sandscale` CLI with `--region eu1`, an SDK call with `region` set to `eu1`, or the API with `?region=eu1` (the call is served there as the person). Use one of them when the person wants their work in Europe; the person's own sign-in applies, so no key is needed once they ran `sandscale login`.
- An organization homed in a region with its own sign-in connects that region's own Sandscale MCP server, when the capabilities name its address (`mcp_url`). Until a region names one, its work goes through the CLI, an SDK or the API.
- A box, its disk, snapshots and secrets stay in the region they were made in; later calls about a box in `eu1` name the same region.
- `eu1` today: boxes of up to 4 vCPU, no object storage, no preview links, no desktop (`builtin:desktop`, workstations). Say so when the work needs one of them.
- Never move work to another region on your own: where the data lives is the person's choice. If a start in one region is refused, tell them why and offer the other region.
- A region nothing reaches (not live, or not serving the person's organization): tell the person; do not retry.
