---
name: browser
description: Use for browser automation, end-to-end tests, scraping or screenshots of a web app with Playwright or Puppeteer. Runs headless Chromium in a Sandscale box instead of on this machine.
---

# Browser automation in a Sandscale box

`builtin:browser` has headless Chromium and Playwright 1.49.1 for Node.js and Python (no browsers of their own: connect to the box's Chromium).

1. `sandbox_create` with `template_id: builtin:browser`, and `network: allowlist` or `full` where offered when pages come from the internet.
2. Start Chromium in the box: `sandbox_run` with `keystone-browser start`. Its DevTools endpoint is `http://127.0.0.1:9222`, inside the box only.
3. Upload your script (`sandbox_upload_file`) and connect to it, for example in Python: `p.chromium.connect_over_cdp("http://127.0.0.1:9222")`, in Node.js: `chromium.connectOverCDP("http://127.0.0.1:9222")`.
4. Run the script with `sandbox_run`. Screenshots and traces: write them to files and read them with `sandbox_download_file`.
5. To test a web app the box serves, start it in the background (`sandbox_process` with `action: start`), wait for its port (`sandbox_output` with `view: port`), then point the script at `http://127.0.0.1:<port>`.
6. `sandbox_stop` when done.

For a full desktop the agent clicks and types in, see the sandscale:desktop skill.
