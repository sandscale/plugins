---
description: Show the Sandscale plan, hours left and the boxes running now
---

Show the person's Sandscale status in a few lines:

1. `sandscale_capabilities`: the plan, vCPU-hours used and left in this period, running boxes and the regions. (`sandscale_read` with `operation: sandscale_usage_get` has the detail.)
2. `sandbox_list`: the running boxes with their template, size and time left.
3. `sandscale_inbox` if it has notices: boxes ending soon, account notices.

Report only what the answers say. Change nothing.
