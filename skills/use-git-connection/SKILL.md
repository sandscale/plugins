---
name: use-git-connection
description: Clone a repository into a Sandscale sandbox and push a branch or open a pull request through the organization's GitHub connection, without putting a git token in the sandbox. Use when work done in a sandbox should come back as a branch or pull request, or a sandbox must fetch a private repository.
---

# Use the organization's GitHub connection from a sandbox

## When to use it

- The user wants a fix made in a sandbox to come back as a branch or a pull request.
- A sandbox must clone a private repository.
- Do not ask the user for a personal access token instead; the connection exists so no token enters the sandbox.

## What it costs

The sandbox counts awake vCPU-hours while it runs; the grant, push and pull request cost nothing extra.

## Before you start

It works only when the organization has connected a source (a GitHub App connection with git in sandboxes turned on) and the repository is bound in the Directory to a project the user is a member of. Check first with `sandscale_read` and `operation: sandbox_sources_list`. Nothing listed: the connection is not set up yet. Say so, and bring the project in with `sandbox_upload_folder` and the result back with `sandbox_download_file` instead; an administrator connects a source in the Sandscale console.

## Steps

1. Create the sandbox (`sandbox_create`). Git through the connection needs no network mode.
2. Grant the repository with `sandscale_call`, operation `sandbox_instances_git_repositories_create`, args `{ "id": "<sandbox id>", "repository": "<owner>/<repo>" }`. The answer has a `grant_id`, a `clone_url`, a `branch_prefix` and `git_config` lines.
3. Each `git_config` line has the form `<key>=<value>` (for example `url.<clone_url>.insteadOf=https://github.com/<owner>/<repo>`). Run `git config --global <key> <value>` for each with `sandbox_run`, then `git clone https://github.com/<owner>/<repo>`.
4. Make the change and run the tests. Commit on a new branch whose name starts with the `branch_prefix`. A push works only when the connection grants write access; then it may create branches under that prefix and update branches this grant created. The default branch, tags and deletes are refused.
5. Push with `git push -u origin <branch>`.
6. Ask the user before opening a pull request, since their team will see it. Then call `sandscale_call`, operation `sandbox_instances_git_pull_requests`, args `{ "id": "<sandbox id>", "grant_id": "<grant id>", "branch": "<branch>", "title": "<title>", "body": "<what changed and how it was tested>" }`, and give the user the link from the answer.
7. Stop the sandbox with `sandbox_stop`. The branches stay in the repository.

`sandscale_read` with operation `sandbox_instances_git_repositories_list` shows the sandbox's grants and the branches it created (on servers without `sandscale_read`, use `sandscale_call`). At most 16 repositories per sandbox.
