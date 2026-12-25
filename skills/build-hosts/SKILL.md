---
name: build-hosts
description: 'Use for a build that needs a governed build host instead of a throwaway box: a large or long build, a cache that must survive, or hardware a pool offers. Leases a host, runs commands in it in the background and reads the output.'
---

# Build hosts

A build host is leased from a pool the organization set up, for a time. Prefer a plain box (the sandscale:builds skill) unless the work needs the host.

1. `build_host_list`: the pools you may lease from (sizes, longest lease) and your active leases.
2. `build_host_lease` with the pool, a `size` and `ttl_seconds`. Say why you need it; the lease is recorded.
3. `build_host_exec` with the lease and the `command`: it waits up to `wait_sec`, then answers the exit code and the last lines, or a `run_id` while it still runs (`background: true` answers at once).
4. A command still running: `build_host_output` with its `run_id`. `build_host_status` shows the lease, its time left and its last runs.
5. `build_host_release` when done; the host is yours until then and the time counts.

A refusal names the pool's limit or the missing permission: tell the person and do not look for another way in. A pool whose access names nobody is leased by the organization's pool administrators only. When the pool's access refuses the person, the refusal names the console page where someone adds people, groups or agents to the pool: give them that link.

Plan limits: Free has build hosts, one lease at a time, up to 2 vCPU and 1 hour, with the package registries only for network, drawn from the same 100 monthly hours; none during a new account's first days. Pro and Max lease up to 4 hours (16 vCPU, open network), Team and Business up to 12. Lab hosts are Team and up.
