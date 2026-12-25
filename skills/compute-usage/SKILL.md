---
name: compute-usage
description: 'Answer questions about Sandscale usage: how much has been used, how many hours are left, what is running and what was done this week, from the usage and activity reads. Use before starting heavy work, when a start is refused for hours or a spend cap, or when the person asks about cost.'
---

# Usage and activity

## Reads (no cost)

- `sandscale_capabilities`: plan, limits and `usage` (included vCPU-hours, used, left, when the month resets). The quickest answer.
- `sandscale_usage_get`: this month across every region against the plan. Its numbers are vCPU seconds: divide by 3,600 for hours. Used and left, overage rate if on, boxes running now and where, the plan's limits.
- `sandbox_compute_activity_get` (`days`, 1 to 371; `scope: me`, or `organization` for Owners and Administrators): per UTC day, what the person did on compute (sandbox commands and starts, batch runs, workspace and workstation sessions, build host leases and jobs, agent runs) with the vCPU-hours of each day. The answer is long: read each group's `headline`, `total`, `vcpu_hours` and `busiest`; do not paste every day.
- `sandbox_list` with `status: running` and `sandscale_inbox`: what runs now and what ends within the hour.
- `sandscale_spend_caps_list`: the caps. Only a person changes a cap.

## How hours count

A box counts awake vCPU-hours (its vCPUs times the hours it runs); paused time is free. Disk above the plan's included size and memory above 4 GiB per vCPU count too. Free also has a daily limit and, in a new account's first days, fewer boxes. A 2 vCPU box for 15 minutes is 0.5 vCPU-hours.

## When a start is refused

- `plan_hours_exhausted` or a `sandscale_limit_reached` that names the month's hours or credits: they are used. Say what is left and when it resets (`usage`). Stop boxes you no longer need. A paid plan may turn on overage in Billing; that is the person's choice.
- `spend_cap_reached`: a cap of the organization, a project, an agent or a task. `sandscale_spend_caps_list` shows which. Only a person raises it.
- `free_plan_limit`, `payment_method_required`: the Free plan's limits, or a size that needs a card. Start smaller or tell the person.
- Boxes, vCPUs or room (`sandscale_limit_reached`, `all_hosts_busy`): see the sandscale:when-refused skill.

Say the numbers plainly ("1,240 of 1,500 vCPU-hours used, resets 1 January") and which boxes are running, so the person can decide what to stop.
