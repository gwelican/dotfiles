---
name: visual-review-without-vision
description: "Verify frontend layout when the model has no vision and no image provider: measure the rendered page in a headless tab and show screenshots to the user"
x-omp-provenance:
  generator: learn
  created: 2026-12-02T08:33:09.754Z
  updated: 2026-12-02T08:33:09.754Z
  sessions:
    - 01a2357d-2f10-7581-8b83-00d15c8154e6
  projects:
    - /var/home/gwelican/git/homelab-projects
---

# Visual review without vision

Use when improving UI with a text-only model and no working vision provider (no chromium for `impeccable shot`, no modlens keys, judge_batch rejects images).

1. Run the app locally; rebuild the binary after `npm run build` if dist is embedded (Go `go:embed`).
2. In the eval browser: `const tab = await browser.tab(name)`, then per breakpoint `await tab.emulate({ viewport: { width: w, height: 900 } })`, `await tab.reload()`, `await tab.waitForText(<a string unique to the loaded state>, 15000)`.
3. Measure in one `tab.evaluate`: `getBoundingClientRect` for each region (heading, tiles, chip strip, toolbar, table), `getComputedStyle` for `flexWrap`/`overflowX`, and `document.documentElement.scrollWidth > clientWidth` for page overflow.
   - Real defects show up as geometry: a wrapped inline-flex item can hang past its flex container's bottom, so a following heading overlaps it (compare container bottom vs next element top).
   - Compare element widths per breakpoint: tiles equal width, 2-column reflow, horizontal scroll containers.
4. `tab.screenshot({path, fullPage})` at each width, then show the PNGs to the user with `Image` inside a `render_ui` card; the user sees them, the model does not.
5. Run the project's own visual gate (e.g. `just visual` in podman) in a clean detached worktree at HEAD; regenerate goldens there, copy back, commit.
6. Run the impeccable detector once at the end: `impeccable detect --json --changed` from the web dir; `[]` is clean.

Do not trust the first evaluate after reload: wait for a string that only the loaded state has, and re-check with a second evaluate if a selector returns null (bundle may be stale).
