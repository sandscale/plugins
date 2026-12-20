---
name: desktop
description: Use when a task needs a real desktop with a screen, mouse and keyboard (computer use, GUI apps, manual browser flows, desktop testing) across sessions. Uses a Sandscale workstation.
---

# Desktop and computer use on a Sandscale workstation

A workstation is a persistent desktop computer that keeps its disk and sleeps when idle.

1. `workstation_list`: the person's workstations, their state and limits. None yet: `sandscale_call` with `operation: workstation_create` (`name`, `cpu_count`, `mem_mb`, `template_id` from `workstation_launch_options`).
2. A sleeping one: `workstation_wake` (computer calls wake it too).
3. Look before you act: `computer_screenshot`. Then `computer_click` (`x`, `y`), `computer_type` (`text`), `computer_key` (`keys`) and `computer_scroll`. Take a screenshot after each step that changes the screen.
4. Commands are faster than clicks when the task allows: the desktop's apps are ordinary programs.
5. When done, let it sleep (`sandscale_call` with `operation: workstation_sleep`); it keeps its disk.

The person may hold the desktop themselves; a refusal says so. Wait for them, do not take it.
