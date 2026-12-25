<img src="assets/icon.svg" width="64" alt="Sandscale">

# Sandscale for Claude

Sandscale gives Claude a machine of its own. This plugin connects Claude to the Sandscale MCP server at `https://mcp.sandscale.dev/mcp` and adds skills that show Claude when and how to use it: run a project's tests in a fresh microVM, fork a sandbox to try several fixes at once, install dependencies through the organization's package registry presets, keep API keys in Sandscale Vault, push a branch through the organization's GitHub connection, share a UI change as a preview link with screenshots, build, drive a browser or a desktop, run long jobs and more. Every sandbox is a Firecracker microVM. It starts with no network unless you choose one, and its disk is deleted when it is stopped.

## Install

You need a Sandscale account. The Free plan needs no card: 100 awake vCPU-hours a month (up to 15 a day), 3 sandboxes at once, up to 2 vCPU each and sessions of up to 4 hours. Sign up at [sandscale.dev](https://sandscale.dev). The first time Claude uses a Sandscale tool, you sign in in your browser and approve the connection; Claude never sees your password.

On claude.ai and in Cowork, add Sandscale from the plugin directory, then connect the Sandscale connector on the plugin's page. In Claude Code:

```
/plugin marketplace add sandscale/plugins
/plugin install sandscale@sandscale
```

Then run `/mcp` and choose Sandscale to sign in.

If you added Sandscale by hand before (`claude mcp add ... https://mcp.sandscale.dev/mcp`), remove that entry after installing the plugin, which already includes the server: `claude mcp remove <name>` (add `--scope user`, `local` or `project` for where you added it). The plugin's first session start names the entry and the exact command; it never edits your configuration.

## What it costs

Sandscale counts awake vCPU-hours: a sandbox's vCPUs times the hours it runs. A 2 vCPU sandbox that runs for 15 minutes uses 0.5 vCPU-hours. Free includes 100 a month, Pro 1,500, Max 5,000, Team 2,000 per member and Business 3,000 per member. Free also includes build hosts: one lease at a time, up to 2 vCPU and 1 hour, with the package registries only. Paused time is free and stopping a sandbox ends the count. Each skill says what its work typically costs, and the skills stop every sandbox they start.

## Commands and skills

Commands, in Claude Code and Cowork:

| Command | What it does |
| - | - |
| `/sandscale:batch` | Runs shards or a sweep as a batch and collects every result. |
| `/sandscale:cleanup` | Stops every sandbox started in this conversation. |
| `/sandscale:preview` | Starts the project's server in a sandbox and checks it through an exposed port. |
| `/sandscale:run` | Runs a command or a script in a fresh sandbox and reports the result. |
| `/sandscale:shell` | Opens a shell in a sandbox that keeps its state between commands. |
| `/sandscale:status` | Shows your plan, hours left and the sandboxes running now. |
| `/sandscale:stop-all` | Lists every running sandbox and stops them all once you agree. |
| `/sandscale:test` | Runs the current project's tests in a new sandbox. |
| `/sandscale:try` | Forks a sandbox to try several approaches at once. |
| `/sandscale:ui-review` | Serves a UI change from a box, shares a team preview link and takes screenshots in light and dark, desktop and phone. |

Skills:

| Skill | What it does |
| - | - |
| `batch-runs` | Runs up to 64 commands in one sandbox or up to 500 sandboxes, and collects the results. |
| `browser` | Drives a headless browser in a sandbox with Playwright. |
| `build-hosts` | Leases a build host, runs commands in it in the background and reads the output. |
| `builds` | Runs full builds, installs and Docker in a sandbox sized for them. |
| `compute-usage` | Reads plan hours left, running boxes and per-day activity. |
| `desktop` | Uses a Sandscale workstation, a full desktop the agent clicks and types in. |
| `fork-and-try` | Forks a prepared sandbox into children and compares one change per child. |
| `install-deps-safely` | Chooses the network mode, checks the registry presets, and asks before changing the organization's policy. |
| `keep-secrets-in-vault` | Asks you for a secret on a Sandscale page and gives it to a sandbox by reference. |
| `live-preview-port` | Runs a server in a sandbox, exposes its port to you only and checks what it serves. |
| `long-runs` | Runs long jobs in the background and follows their output. |
| `network-access` | Picks none, allowlist or open web, checks hosts, adds hosts to a box and says what only a person can change. |
| `object-storage` | Lists and creates object storage buckets and gets a box its keys without the keys passing through the chat. |
| `private-networks` | Boxes reach each other by name on a private network with no internet path between them. |
| `regions` | Chooses the region (us1 by default, eu1 in Europe), says how to reach eu1 and what eu1 does not offer. |
| `run-tests-in-sandbox` | Uploads the project, installs, runs the tests (as shards for a slow suite), reads the failures, stops the sandbox. |
| `sandbox-basics` | The everyday mechanics of a sandbox: templates, files, output views, disk, time and the inbox. |
| `snapshots` | Saves a prepared sandbox as a snapshot to start from again, or forks it into copies. |
| `ui-review` | Serves a UI change from a box, shares a team preview link and takes desktop and phone screenshots in light and dark. |
| `ui-screenshots` | Takes desktop and phone screenshots in light and dark and reports overflow and console errors. |
| `untrusted-code` | Runs downloaded or generated code in a sandbox with no network unless it needs one. |
| `use-git-connection` | Grants a sandbox one repository through your GitHub connection and opens a pull request. |
| `when-refused` | Maps each refusal code to the next step: retry, queue, free something, use another way or ask the person. |
| `workspaces` | Works in a workspace or workstation, which keeps its disk between sessions. |

The `sandscale-runner` subagent owns one sandbox for one task (a build, a test run, an install, untrusted code), does the work in it and stops it at the end.

## Hooks (Claude Code)

Three hooks run one local POSIX `sh` script, `hooks/sandscale-hook.sh`. Installing the plugin is the opt-in: they work without the Sandscale CLI. They never block a command, never change a permission decision and print at most one short line each.

| Hook | What it does |
| - | - |
| SessionStart | With the Sandscale CLI signed in: one line with your plan, vCPU-hours left and sandboxes running (`sandscale usage --json`). Without it: once per session, one line for Claude that Sandscale is connected through MCP and when to use it. Once, if you also added Sandscale to Claude Code by hand, the command that removes the old entry. |
| PreToolUse on Bash | Before a heavy or risky shell command (a downloaded script run, Docker, a whole test suite, a full build, a package install), one note that it could run in a sandbox, once per kind and session. The command always runs as you asked. |
| Stop | With the CLI signed in: when the sandboxes still running change, one line naming them with the time they have left. Without it: one line only when this session started more sandboxes than it stopped. |

Turn them all off with `SANDSCALE_HOOKS=off` (for example in the `env` of your Claude Code `settings.json`), or keep some with `SANDSCALE_HOOKS=start,bash,stop`.

## Data

This plugin contains Markdown, JSON and one POSIX `sh` script. The script runs only as the three hooks above. It calls only the local `sandscale` CLI, and only when that CLI is installed; it reads your Claude Code MCP configuration (`~/.claude.json` and the project's `.mcp.json`) only to find a duplicate Sandscale entry and never edits it; it sends nothing anywhere else and never blocks a command. It keeps a small state folder on your computer (a signed-in marker and, per session, the notes already given; session files older than 7 days are removed). Turn it off with `SANDSCALE_HOOKS=off`.

When Claude calls a Sandscale tool, the request goes to `mcp.sandscale.dev` and runs as you, with your plan and permissions. The files and commands Claude sends are those you ask it to run; they go to your own sandboxes in the region you choose (the United States by default). Sandscale records each tool call in your organization's audit log (the tool, region, outcome and app, never the arguments). Secret values are typed by you on a Sandscale page and are never returned to Claude. Sandscale does not use your data to train AI models.

## Disconnect

Remove the Sandscale connector in Claude's settings, or disconnect it in the Sandscale console under Settings, Connected agents. Disconnecting ends the connection's sessions at once.

## Links

- Docs: https://sandscale.dev/docs/guides/connect-claude-chatgpt
- Pricing: https://sandscale.dev/pricing
- Privacy notice: https://sandscale.dev/privacy
- Terms of service: https://sandscale.dev/terms
- Support: support@sandscale.dev or https://sandscale.dev/support

MIT license. This plugin is generated from Sandscale's plugin source; changes made here directly are replaced by the next release.
