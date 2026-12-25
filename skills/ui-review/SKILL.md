---
name: ui-review
description: Build a UI change in a Sandscale box, serve it, and give the team a preview link plus screenshots (desktop and phone, light and dark) for review. Use when the user or a task wants a UI change seen, reviewed or shared, or asks for screenshots or a preview link of a web page or app.
---

# Review a UI change: preview link and screenshots

One box builds, serves and photographs the app (a plain server check: the sandscale:live-preview-port skill).

## What it costs

The box counts awake vCPU-hours for the whole review window. `builtin:browser` starts with 2 vCPU: 1 hour is 2 vCPU-hours. First tell the person the window (default 1 hour, at most 24), the cost and the hours left (`sandscale_capabilities` `usage`). Ports, links, screenshots: free.

## Steps

1. First `sandbox_list` with `status: running`: a box named `ui-review-<project>` is this project's earlier preview: reuse it (upload, build, restart the server; `sandbox_instances_preview_links_list` shows its live link, else make one) instead of starting a second. Else `sandbox_create` with `name: ui-review-<project>`, `labels: {"kind": "ui-review"}`, `template_id: builtin:browser` (Chromium, Playwright, Node.js, Python), `cpu_count: 2`, `mem_mb: 2048`+, `ttl_seconds` the review window, `network: allowlist`. No Go or Java here: build in the project's template, download the built folder.
2. Bring the project in: `sandbox_upload_folder` to `/workspace/app` (500 files, 3 MiB; no dependency folders, `.git`, build output, env files), or clone it through the git connection (the sandscale:use-git-connection skill).
   A connected repository can start the box directly with `repo` and `ref` (the sandscale:sandbox-basics skill).
3. Install and build with the lockfile commands (the sandscale:install-deps-safely skill). A refused host: name it; do not widen the network.
4. Secrets never go into the box or the chat: no key, token or env file. A needed value: the sandscale:keep-secrets-in-vault skill (`vault_env`). Prefer test data.
5. Serve the production build if there is one (`npx vite preview --host 0.0.0.0 --port 4173`), else the dev server, with `sandbox_process` `start`; wait with `sandbox_output` `view: port` (else `view: logs`). Links use a `*.sandscale.page` host; a dev server that checks host names answers 403 "Blocked request": in the box's config set Vite `server.allowedHosts` or `preview.allowedHosts` (webpack `allowedHosts`) to `['.sandscale.page']`, and tell the person.
6. Ask before sharing. Then `sandscale_call`: `sandbox_port_expose` with `{ "id": "<id>", "port": <port>, "ttl_seconds": <window> }`, then `sandbox_instances_ports_preview_links` with `{ "id": "<id>", "port": "<port>", "visibility": "team", "ttl_seconds": <window> }` (a link cannot outlast the exposure). Check it with `sandbox_port_request`.
   - A team link opens for signed-in organization members.
   - `visibility: "public"` (anyone with the address) only if the person asks for it. Needs the organization's setting (`sandbox_policy_public_preview_get`) and a paid plan. Setting off: an administrator turns it on; do not try.
   - `preview_links_unavailable`: no links; still take screenshots.
7. Take the screenshots with the sandscale:ui-screenshots skill: pages the change touches, 1440 and 390 wide, light and dark, with overflow and console checks.
8. Save them in a temp folder or one the user names (not the repository), look at them, and report: link and end time, every path, what is wrong per page, overflow and errors (or none), your box changes, the cost.
9. A pull request: the connection opens pull requests (`sandbox_instances_git_pull_requests`) but cannot comment on one or attach images. For one you open (person agrees) put link and findings in its `body`; for an existing one, give text to paste.
10. One preview per piece of work: publishing a new box for it, first `sandbox_stop` the older `ui-review-` box (it revokes that link) and tell the person which link ended. Keep the box for the window; extend only when asked (`sandbox_set_timeout`). `sandbox_stop` when the review is done: it ends links and deletes the disk. A link revoked in the console (a tool needs the person's approval): the links list shows none active, so stop the box.

A port policy refusal is the organization's setting: pass it on.
