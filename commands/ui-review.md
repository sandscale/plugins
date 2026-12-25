---
description: Serve a UI change from a Sandscale box and share a team preview link with desktop and phone screenshots
argument-hint: "[start command] [port] [pages]"
---

Review the UI change in this project in a Sandscale box, following the sandscale:ui-review skill (and the sandscale:ui-screenshots skill for the images).

Use the build and start commands, port and pages the user gave ($ARGUMENTS), or find them in the project files and the changed files (for example `npm run build`, `vite preview`, the routes whose files changed). Say the review window and its cost in vCPU-hours first. Ask before creating the preview link. Report the link, the paths of the screenshots, overflow and console findings, and when the link ends. Stop the sandbox when the user says the review is done.
