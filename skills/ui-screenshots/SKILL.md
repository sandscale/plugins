---
name: ui-screenshots
description: Take full-page screenshots of a web page served in a Sandscale box at desktop 1440 and phone 390 widths in light and dark, and report horizontal overflow and console errors. Use inside ui-review, or when only screenshots or a layout check of a running page are wanted.
---

# Screenshots and layout checks in a box

The page must be served in the same `builtin:browser` box (see the sandscale:ui-review skill, the sandscale:browser skill).

1. `sandbox_run` `keystone-browser start` (DevTools on `127.0.0.1:9222`, inside the box).
2. `sandbox_upload_file` the script below to `/workspace/shots/shots.mjs`.
3. `sandbox_run` `cd /workspace/shots && node shots.mjs http://127.0.0.1:<port> /workspace/shots/out / <more paths>`: the pages the change touches, `/` if unsure. A page behind a sign-in needs a test account the person gives you, its password kept in Vault, never a real person's.
4. It writes `<page>-desktop-1440-light.png`, `-dark`, `-phone-390-light`, `-dark` and `report.json`. Read the report: say every `overflowX: true` (with `wide`, the offending elements) and every error. A lone 404 for `/favicon.ico` is common: mention it.
5. Light and dark differ only where the app follows `prefers-color-scheme`: identical pair, say "no dark scheme", not "pass".
6. Bring files back. With the `sandscale` CLI: `sandscale sandbox file-read --id <id> --path <png> --json`, base64-decode `content` into a file. Without it: `sandbox_download_file` returns it inline (base64); write it with a shell command, as JPEG (`type: 'jpeg', quality: 80` in the script) if large.
7. A state past first paint (dialog, filled form): copy the script, add click and wait steps before `page.screenshot`.

```js
import { chromium } from 'playwright'
import fs from 'node:fs'
const [base, out, ...paths] = process.argv.slice(2)
if (!base || !out || !paths.length) { console.error('usage: node shots.mjs <base-url> <out-dir> <path>...'); process.exit(2) }
fs.mkdirSync(out, { recursive: true })
const sizes = [['desktop', 1440, 900, false], ['phone', 390, 844, true]]
const browser = await chromium.connectOverCDP('http://127.0.0.1:9222')
const report = []
for (const [name, width, height, mobile] of sizes) for (const scheme of ['light', 'dark']) {
  const ctx = await browser.newContext({ viewport: { width, height }, isMobile: mobile, hasTouch: mobile, colorScheme: scheme })
  for (const p of paths) {
    const page = await ctx.newPage()
    const errors = []
    page.on('console', (m) => m.type() === 'error' && errors.push('console: ' + m.text()))
    page.on('pageerror', (e) => errors.push('pageerror: ' + e.message))
    page.on('requestfailed', (r) => errors.push('requestfailed: ' + r.url()))
    const resp = await page.goto(new URL(p, base).href, { waitUntil: 'networkidle', timeout: 30000 })
    const o = await page.evaluate(() => {
      const de = document.documentElement
      const wide = [...document.querySelectorAll('body *')].filter((e) => e.getBoundingClientRect().right > de.clientWidth + 1).slice(0, 5).map((e) => e.tagName.toLowerCase() + (typeof e.className === 'string' && e.className ? '.' + e.className.split(' ')[0] : ''))
      return { scrollWidth: de.scrollWidth, clientWidth: de.clientWidth, overflowX: de.scrollWidth > de.clientWidth + 1, wide }
    })
    const slug = p === '/' ? 'home' : p.replace(/^\/|\/$/g, '').replace(/[^a-z0-9]+/gi, '-')
    const file = `${out}/${slug}-${name}-${width}-${scheme}.png`
    await page.screenshot({ path: file, fullPage: true })
    report.push({ path: p, size: `${name} ${width}`, scheme, status: resp?.status(), file, ...o, errors })
    await page.close()
  }
  await ctx.close()
}
fs.writeFileSync(`${out}/report.json`, JSON.stringify(report, null, 2))
for (const r of report) console.log(r.status, r.path, r.size, r.scheme, 'overflowX=' + r.overflowX, 'errors=' + r.errors.length, r.file)
await browser.close()
```
