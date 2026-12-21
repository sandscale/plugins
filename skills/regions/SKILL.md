---
name: regions
description: Use when the person names a region, wants their work kept in Europe or the United States, or a start is refused for the region. Covers us1 (the default) and eu1 and what eu1 does not offer yet.
---

# Regions

- `us1` is the default. `sandscale_capabilities` lists every region and whether it can start boxes from this server (`startable_here`). `sandscale_read` with `operation: regions_list` shows them too.
- A region is named in the call: `sandscale_call` with `operation: sandbox_create` and `args` such as `{ "region": "eu1", "template_id": "builtin:python", "cpu_count": 2 }`. Every later call about that box takes the same `region`. A box, its disk, snapshots and secrets stay in the region they were made in.
- `eu1` today: boxes of up to 4 vCPU, no object storage, no preview links, no desktop (`builtin:desktop`, workstations). Say so when the work needs one of them.
- Never move work to another region on your own: where the data lives is the person's choice. If a start in one region is refused, tell them why and offer the other region.
- A region that is not startable from this server: tell the person; do not retry.
