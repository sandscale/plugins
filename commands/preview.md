---
description: Start this project's server in a Sandscale sandbox and check it through an exposed port
argument-hint: "[start command] [port]"
---

Start the project's web app or API server in a Sandscale sandbox and check it, following the sandscale:live-preview-port skill.

Use the start command and port the user gave ($ARGUMENTS), or find them in the project files (for example `npm run dev`, `python -m http.server`). Report whether the server listens, what `/` answers (status and a one-line summary), and the sandbox id. Ask before creating a preview link. Stop the sandbox when the user is done.
