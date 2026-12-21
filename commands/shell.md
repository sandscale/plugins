---
description: Open a shell in a Sandscale box that keeps its state between commands
argument-hint: '[template]'
---

Open a shell session in a Sandscale box. Template, if given: $ARGUMENTS (otherwise `builtin:base`).

1. `sandbox_create` with that `template_id`.
2. Start an interactive shell that keeps its state between calls: `sandbox_process` with `action: start`, `command: bash`, `interactive: true` and `pty: true`. Send each line with `sandbox_process`, `action: send` and `input`, and read the answer with `sandbox_output` (`process_id`, `view: logs`).
3. Tell the person they can open the same box in their own terminal with `sandscale sandbox terminal <sandbox id>` (the Sandscale CLI).
4. Keep the box until the person says they are done, then `sandbox_stop` it.
