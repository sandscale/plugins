---
name: live-preview-port
description: Run a web app or API server in a Sandscale sandbox and reach it through an exposed port, then optionally share a preview link. Use when the user wants to see or test a running server, check a page renders, call an API the sandbox serves, or share a preview with their team.
---

# Preview a server running in a sandbox

## When to use it

- The user wants to check that a web app starts and serves pages, or call an API it serves.
- The user wants a link to show a running preview to their team (where the deployment offers preview links; `eu1` offers none, see the sandscale:regions skill).
- The sandbox keeps no inbound network: a port is reached only through Sandscale, and only by the person who exposed it unless they share a preview link.

## What it costs

The sandbox counts awake vCPU-hours for as long as the server runs (a 2 vCPU sandbox for 30 minutes is 1 vCPU-hour), so stop it when the preview is done. Exposing a port costs nothing extra. Preview links, where the deployment offers them, are shared with the team.
Public links depend on the plan: Free shares with the team only, paid plans with the team or publicly.

## Steps

1. Create the sandbox, upload the project and install (see the sandscale:run-tests-in-sandbox skill and the sandscale:install-deps-safely skill).
2. Start the server in the background with `sandbox_process` action `start` and a command that listens on a port, for example `npm run dev -- --host 0.0.0.0 --port 3000` or `python -m http.server 8000`. Keep the `process_id`.
3. Wait until it listens: `sandbox_output` view `port` with `sandbox_id` and `port` (on servers without that view: `sandbox_process` action `wait_port`). If it does not listen, read the log with `sandbox_output` view `logs` and the `process_id` (or `sandbox_process` action `logs`).
4. Expose the port with `sandscale_call`, operation `sandbox_port_expose`, args `{ "id": "<sandbox id>", "port": <port>, "ttl_seconds": 3600 }`. It is reachable by this user only.
5. Check it from here with `sandscale_call`, operation `sandbox_port_request`, args `{ "id": "<sandbox id>", "port": "<port>", "path": "/" }`. Report the status code and what the page or API answered, briefly.
6. To let the user open it in a browser or share it with the team, ask first, then call `sandscale_call` with operation `sandbox_instances_ports_preview_links`, args `{ "id": "<sandbox id>", "port": "<port>", "visibility": "team", "ttl_seconds": 3600 }`.
   `visibility: "public"` only if the user asks and the plan allows it.
   A link cannot outlast its exposure: give both the same `ttl_seconds` (60 to 86400). Team links open for signed-in members of the organization only. Check who may open it and what is offered with `sandbox_instances_preview_links_list` (it names the `visibilities` offered now).
   Dev servers that check host names (Vite, webpack dev server) answer 403 "Blocked request" for the link's `*.sandscale.page` host: allow `.sandscale.page` in the box's copy of the config. The check through `sandbox_port_request` passes even then, so look at the answer's status when the person reports a block.
   Give the user the link. If the answer is `preview_links_unavailable`, links are not offered on this deployment yet: say so, and keep checking pages for the user with `sandbox_port_request` (any `path`, `method` and `body`).
7. To end a link early: `sandbox_instances_preview_links_delete` (only the person who shared it or started the box; it may wait for their approval, and sessions end within 5 seconds), or stop the sandbox with `sandbox_stop`, which ends the exposure and every link. For a review with screenshots see the sandscale:ui-review skill.

## When something is refused

A refusal from the port policy (exposure off, port outside the allowed range, limit reached) is the organization's setting: tell the user what it says. Its rules are readable with `sandscale_read`, operation `sandbox_policy_port_exposure_get`.
