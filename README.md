# Sandscale for Claude

![Sandscale](assets/icon.png)

Sandscale gives Claude a machine of its own. This plugin connects Claude to the Sandscale MCP server at `https://mcp.sandscale.dev/mcp` and adds skills that show Claude when and how to use it: run a project's tests in a fresh microVM, fork a sandbox to try several fixes at once, install dependencies through the organization's package registry presets, keep API keys in Sandscale Vault, push a branch through the organization's GitHub connection, check a server running in a sandbox, and run batches of shards or sandboxes.

Every sandbox is a Firecracker microVM. It starts with no network unless you choose one, and its disk is deleted when it is stopped.

## Requirements

- A Sandscale account. The Free plan needs no card: 100 awake vCPU-hours a month, 3 sandboxes at once, up to 2 vCPU each and sessions of up to 4 hours. Sign up at [sandscale.dev](https://sandscale.dev).
- The first time Claude uses a Sandscale tool, you sign in to Sandscale in your browser and approve the connection. Claude never sees your password.

## Install

On claude.ai and in Cowork, add Sandscale from the plugin directory, then connect the Sandscale connector on the plugin's page. In Claude Code:

```
/plugin install sandscale --marketplace sandscale/claude-plugin
```

Then run `/mcp` and choose Sandscale to sign in.

## What it costs

Sandscale counts awake vCPU-hours: a sandbox's vCPUs times the hours it runs. A 2 vCPU sandbox that runs for 15 minutes uses 0.5 vCPU-hours. Free includes 100 a month, Pro 1,500, Max 6,000 and Team 2,000 per member. Paused time is free and stopping a sandbox ends the count. Each skill says what its work typically costs, and the skills stop every sandbox they start.

## Use it

Ask in plain words, for example:

- "Run this repo's tests in a Sandscale sandbox and tell me what fails."
- "Try these two fixes in parallel sandboxes and keep the one that passes."
- "Install the dependencies in a sandbox, not on my laptop."
- "This script needs my OpenAI key. Put it in Vault and run the script in a sandbox."
- "Start the dev server in a sandbox and check the home page loads."
- "Run the test suite as 8 shards and show me the failures."
- "Open a pull request from the sandbox with the fix."

Commands, in Claude Code and Cowork:

| Command | What it does |
| - | - |
| `/sandscale:test` | Runs the current project's tests in a new sandbox. |
| `/sandscale:try` | Forks a sandbox to try several approaches at once. |
| `/sandscale:preview` | Starts the project's server in a sandbox and checks it through an exposed port. |
| `/sandscale:batch` | Runs shards or a sweep as a batch and collects every result. |
| `/sandscale:cleanup` | Stops every sandbox Claude started in this conversation. |

## Skills

| Skill | What it does |
| - | - |
| `run-tests-in-sandbox` | Uploads the project, installs, runs the tests, reads the failures, stops the sandbox. |
| `fork-and-try` | Forks a prepared sandbox into children and compares one change per child. |
| `install-deps-safely` | Chooses the network mode, checks the registry presets, and asks before changing the organization's policy. |
| `keep-secrets-in-vault` | Asks you for a secret on a Sandscale page and gives it to a sandbox by reference. |
| `use-git-connection` | Grants a sandbox one repository through your GitHub connection and opens a pull request. |
| `live-preview-port` | Runs a server in a sandbox, exposes its port to you only and checks what it serves. |
| `batch-runs` | Runs up to 64 commands in one sandbox or up to 500 sandboxes, and collects the results. |

## Data

This plugin contains only Markdown and JSON. It runs no code on your computer and adds no hooks.

When Claude calls a Sandscale tool, the request goes to `mcp.sandscale.dev` and runs as you, with your plan and permissions. The files and commands Claude sends are those you ask it to run; they go to your own sandboxes in Sandscale's United States region. Sandscale records each tool call in your organization's audit log (the tool, region, outcome and app, never the arguments). Secret values are typed by you on a Sandscale page and are never returned to Claude. Sandscale does not use your data to train AI models.

- Privacy notice: https://sandscale.dev/legal/privacy
- Terms of service: https://sandscale.dev/legal/terms
- Support: support@sandscale.dev or https://sandscale.dev/support

## Disconnect

Remove the Sandscale connector in Claude's settings, or disconnect it in the Sandscale console under Settings, Connected agents. Disconnecting ends the connection's sessions at once.
