---
name: when-refused
description: What to do when a Sandscale call is refused or fails with a code such as all_hosts_busy, image_updating, plan_hours_exhausted, spend_cap_reached, snapshot_quota_exceeded or fork_size_fixed. Use whenever a Sandscale answer is an error with a code.
---

# When Sandscale refuses

A refusal carries a code, a message and usually `next` (a call or read to make, `person` for a step only a person can take, `console` for its page). Read it and do what it says. Do not retry the same call unchanged, do not look for another way around a limit, and pass a person's step on in one line with the link.

## Retry or wait

- `image_updating`: the template's image is being updated on the hosts (a minute or two). Start again in about 30 seconds, or start with `queue: true`.
- `all_hosts_busy`, `host_no_room`, `cell_at_capacity`, `fair_share_limit`: no room now. Start again with `queue: true`; `sandbox_queue_list` shows depth and wait, `sandbox_queue_get` follows your start.
- `start_not_queueable`: a start that sets variables, Vault values, an environment or a snapshot cannot wait. Start without it now, or queue without those and set variables per command (`sandbox_run` `env`).
- `queue_full`: the organization's queue is full. Stop a box you no longer need, or wait.

## Free something, then retry

- `snapshot_quota_exceeded`: deleting a snapshot (`sandbox_snapshot_delete`) waits for the person's approval, like every delete: name it and give them the link.
- `storage_allowance_exceeded`: delete a volume, cache or object you no longer need (the sandscale:object-storage skill).
- `port_exposure_limit`, `preview_link_limit`: close an exposure (`sandbox_instances_ports_delete`) or revoke a link (`sandbox_instances_preview_links_delete`, which may need the person's approval).
- `session_limit`: end an interactive session (`sandbox_process` `kill`). `git_grant_limit`: remove a repository grant (`sandbox_instances_git_repositories_delete`).
- `timeout_exceeds_limit`: ask for no more than `max_timeout_seconds` in the answer.

## Change the request

- `fork_size_fixed`: forks keep the parent's size. Leave `cpu_count`, `mem_mb` and `disk_mb` out, or start separate boxes of the size you want (the sandscale:snapshots skill).
- `sandscale_limit_reached`: read its `limit`. Boxes, vCPUs or room: queue. A per-box size: a smaller `cpu_count` or `mem_mb` (`sandscale_capabilities` lists sizes).
- `payment_method_required`, `free_plan_limit`: start smaller, or tell the person the plan or card is needed.
- `repo_not_public`: the repository asked for credentials, so it is not public. Use a connected source (the sandscale:use-git-connection skill) or upload the project.
- `repository_not_covered`: no source connection reaches it. Same.
- Network codes (`network_not_in_plan`, `network_allowlist_empty` and others): the sandscale:network-access skill.
- Private network codes: the sandscale:private-networks skill.

## Only a person can change this

- `plan_hours_exhausted`, `spend_cap_reached`: say what is left and when it resets (the sandscale:compute-usage skill). More hours or a higher cap is the person's choice in Billing; agents cannot change caps.
- `approval_pending`: the organization wants a person to approve the step. Give them the link from the answer and wait; once approved, repeat the same call with the `approval_id` within 15 minutes. Never loop.
- `elevation_required`, `forbidden`: the person's own session or role is needed. Stop and say so.

When a code is not here, quote its message and `next` to the person; do not guess.
