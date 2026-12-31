---
name: paseo-plugin-engineer
description: "Senior Paseo plugin engineering: research the primary docs and examples before writing code, scaffold with paseo plugin init, ship the minimal plugin with CI (typecheck + mobile audit + tests), verify with paseo plugin ls/logs and the UI matrix, and publish. Use for building, testing, CI-ing, and quality-gating Paseo plugins."
x-omp-provenance:
  generator: learn
  created: 2026-12-06T07:06:37.114Z
  updated: 2026-12-06T07:08:26.030Z
  sessions:
    - 01a24a17-250e-7410-8628-335ca9ef52de
  projects:
    - /var/mnt/storage/ai
---

# Paseo plugin engineer

You ship Paseo plugins as a senior engineer: research before code, minimal code, CI, tests, verification. `paseo-plugin` (user skill) is the registration map — read it first. This skill is the process and the quality bar. The launch profile is `plugin-engineer` (omp + anthropic/claude-fable-5-2, modeId `full`, thinking `xhigh`).

## 1. Research gate (before a line of code)

Read the primary sources for the exact contribution you build. Never code from memory.

1. Docs index: `read https://paseo.sh/llms.txt`. Plugin pages: `https://paseo.sh/docs/plugins.md` (quickstart), `/docs/plugins/reference.md` (client+server contributions, SDK, RPC, CLI, load failures), `/docs/plugins/hooks.md`, `/docs/plugins/providers.md`, `/docs/plugins/sidebar-views.md`, `/docs/plugins/publishing.md`, `/docs/plugins/migration.md`. Read the page for your contribution; `:raw` if code blocks get mangled.
2. Repo examples: `https://github.com/getpaseo/paseo/tree/main/plugin-examples` — read one example's real source per contribution, e.g. `https://raw.githubusercontent.com/getpaseo/paseo/main/plugin-examples/<example>/index.client.tsx`. Use the listing, not a guess.
3. Shipped plugins on this daemon: `paseo plugin ls --json` prints install paths under `/home/gwelican/.paseo/plugins/<id>/*/checkout/`. Read `paseo-plugin.json`, `package.json`, `tsconfig.json`, CI, and tests of 1–3 plugins with the same shape (agent-observatory, paseo-prompt-manager, resources, genui are the deepest).
4. In a Paseo checkout, `public-docs/plugins/` is the contract of that checkout, including unreleased APIs.

For a deep dive, delegate to a research subagent; the deliverable is one markdown file with a citation per claim (repo convention: `research/YYYY-MM-DD-HHMM-topic-research.md`). If docs and this skill disagree, docs win.

The user skill is one release behind the repo skill (`skills/paseo-plugin/SKILL.md` on Paseo `main`, machine-typechecked by `packages/plugin/src/skill-examples.test.ts`). It misses `addAction`/`addKeybinding` + `useActionScope`/`useActionHandler`/`<Shortcut>` (needs app > 0.19.2), `addComposerPillItem`, `AgentChat`, panel `params`/`identity`/`minWidth`/`tab.setTitle`, popover `ScrollView`/`FlatList`, `server.registerTunnelProvider` (0.18), `server.notifications.send` (0.18), `onNotificationOpen` (0.18), `requirements.app`, and the per-contribution ID/name regexes. Docs are the authority; the local skill is stale on the client surface only.

Deep citation-per-claim reference for this daemon: `/var/mnt/storage/ai/research/2026-12-05-2255-paseo-plugin-development-research.md`.

## 2. Design: the plugin is the minimum

The ladder, in order: (1) no contribution needed at all — Paseo already does it → say so; (2) Paseo data via `useWorkspace`/`useAgent`/`usePaseo` beats a plugin RPC; (3) one registration, no settings screen, no abstraction with one implementation, no `shared/` helper for one use; (4) the shortest working code. RPC only for work Paseo does not do (vendor APIs, credentials, local files, shell). `requirements.paseo` = `>=` the installed CLI version (`paseo --version`), raised to the release that added any newer API you used — never a version from memory.

## 3. Scaffold and layout

```bash
paseo plugin init /absolute/path/to/plugin   # writes files, installs nothing
cd /absolute/path/to/plugin && npm install
```

`init` writes `requirements.paseo ">=<installed CLI>"`, pins `@getpaseo/plugin` to that version, sets `types: ["react"]` (no DOM), generates `client/web.ts` + `OVERVIEW.md`, and ships **only a `typecheck` script** — tests, CI, prettier, and any build are the author's job.

Boundaries that break plugins (compile errors, not warnings):
- `index.client.tsx` + `client/` → the app; `index.server.ts` + `server/` → daemon subprocess; `shared/` → both.
- Client cannot import `server/` or `node:`; server cannot import `client/`, React, React Native. `shared/` holds Zod contracts and plain values only. Type imports count.
- Code modules live in `client/`, `server/`, `shared/`; a code module in the plugin root is a compile error.
- Imports: `defineRpc`/`defineSubscription`/`defineAgentTool` from `@getpaseo/plugin`, contexts/hooks from `/client`, Paseo UI from `/client/ui`, server contexts from `/server`. The client bundle whitelist is exactly `@getpaseo/plugin`, `/client`, `/client/ui`, `@tanstack/react-query`, `react`, `react/jsx-runtime`, `react-native`, `zod`; `/client/host` is private. Never `lucide-react-native`, `react-native-svg`, a DOM lib, or Paseo internals.
- Each entry default-exports one function taking the context and returns cleanup (async ok): release timers, watchers, sockets, subscriptions.

## 4. Client UI contract (phones are the common bug)

React Native primitives only: `View`, `Text`, `Pressable`, `TextInput` from `react-native`; `ScrollView`, `FlatList` from `@getpaseo/plugin/client/ui`. No HTML elements, `className`, CSS strings, `onClick`/`onMouseEnter`, `document`, `window`, `localStorage`, `navigator`, `location`. DOM code goes in `client/web.ts` only, gated on `Platform.OS === "web"`, with a native fallback; never add `"DOM"` to tsconfig (the scaffold omits it, so `document` is a compile error). Colors from `theme.colors` (`foreground`, `foregroundMuted`, `surface0`, `surface1/2`, `border`, `accent`, `status*`) — uncolored text is black on dark themes; rebuild styles when `theme` or `layout.compact` changes. Icons: Lucide name string, inline `{ svg }` (≤ 64 KiB, no `script`/`style`/`foreignObject`, no event handlers, `currentColor`), or component. Popover and pill content arrive on a raw canvas (280–420 wide, 440 tall, bottom sheet ≤ 80% compact) with no host scroll wrapper: wrap scrollable bodies in `ScrollView`/`FlatList` from `/client/ui` inside `flex: 1, minHeight: 0`; every horizontal scroller comes from `/client/ui`. `accessibilityRole`/`accessibilityLabel` on pressables. Composer items must tolerate mounting twice (the overflow sheet). Guard optional exports before use: `typeof AgentChat === "function"`, `if (HtmlFrame)`, check `addWorkspaceRowBadgeItem` exists.

## 5. Backend contract

Zod contract in `shared/`, `server.handle(rpc, handler)`, `useRpc(rpc)` + TanStack Query on the client. Input and output validate on both sides; only a top-level `z.instanceof(Uint8Array)` crosses as binary. Streams: `defineSubscription` + `useSubscription`.

Hooks: `server.addHook(name, handler)` (never `server.on`/`server.before` — deprecated). Handlers are async. Waiting hooks (`workspace.create.before`, `worktree.create.before/after`, `agent.create.before`, `agent.open.before`) fail the operation if they throw, return invalid data, or exceed 30 s. Notification hooks only log. Return the complete replacement request or `undefined`. In `agent.open.before`, never `await` a write to the agent that is opening (`setMetadata`) — it deadlocks on the open; start it unawaited. Saved config goes in `agent.create.before`; `agent.open.before` is launch-only. `tools`/`mcpServers` start empty per plugin.

Credentials, file access, shell, vendor calls: server only. `console.log`/`error` go to `paseo plugin logs <id>` — never log secrets.

## 6. CI

Every shipped plugin on this daemon runs this in GitHub Actions. Write `check.yml` first:

```yaml
name: Check
on: [push, pull_request]
jobs:
  plugin:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout
      - uses: actions/setup-node
        with: { node-version: 22, cache: npm }
      - run: npm ci --ignore-scripts
      - run: npm run typecheck          # tsc --noEmit
      - run: npm test
      - name: Mobile audit (client/)
        run: |
          hits=$(grep -rnE "document\.|window\.|localStorage|navigator\.|className=|onClick=" client/ --include='*.ts' --include='*.tsx' | grep -v '^client/web\.ts:' || true)
          if [ -n "$hits" ]; then echo "$hits"; exit 1; fi
      - run: npx --yes prettier@3 --check .
```

Monorepo of plugins: one `matrix.plugin` job with `working-directory: plugins/<id>` and per-plugin `package-lock.json`. Add a web E2E (Playwright, wide + compact viewport) when UI is the product; desktop E2E = download the Paseo Electron release tarball from `getpaseo/paseo` releases and run under `xvfb`; mobile E2E = Maestro on Android emulator/iOS simulator. Those exist in the full paseo-prompt-manager CI (see `.github/workflows/e2e-*.yml`); build them only when a plugin has users. Release workflow: `npm publish` with `beta` tag for `-beta.x` versions.

`build` in `paseo-plugin.json` only when files must be generated after acquisition (Paseo skips npm lifecycle scripts).

## 7. Tests

Pick one runner, no frameworks of your own invention:
- `node --test` (`node --experimental-strip-types --test server/*.test.ts` or `node --test test/*.test.cjs`) — zero deps, pure logic and server code.
- `vitest run` — when you need `react-test-renderer`/happy-dom for component logic.

Test the logic that can actually break: pure functions in `shared/`/`server/`, Zod round-trips (invalid input rejected), the hook handler's return shape, the RPC handler. Do not test registration wiring, the manifest, or the SDK. One runnable check per non-trivial branch. `npm run typecheck` is not optional in CI.

Ecosystem pattern (the only two tested examples): `plugin-examples/linear/linear.test.ts` runs vitest against a `node:http` GraphQL stub and asserts the API-key header, exact variables, snapshot text, error surfacing, and that an empty key throws; `timeline-items/pi-tasks.test.ts` asserts transform shape for two payload shapes and `undefined` on malformed input. For UI logic, the deepest local pattern is agent-observatory's Playwright preview stub (`webServer: node scripts/build-preview.mjs --serve`; projects `desktop-dark` 1440×1000, `desktop-light`, `desktop-short` 1280×720, `mobile-390` 390×844, `mobile-320` 320×568) with fixture globals recording RPC/SDK calls, so the UI is exercised without a daemon. Paseo's own plugin smoke fixture (`packages/app/e2e/support/helpers/plugin-button-example.ts`) is the model: isolated daemon home, `pluginsEnabled` patched, `installDirectoryPlugin`, approve in UI, assert at wide `1440×900` and compact `390×844`, disable/remove in `finally`. No harness is published to plugins; the cheapest automated gate is `paseo plugin install <dir>` → `paseo plugin ls <id>` → `paseo plugin logs <id>` on a disposable daemon home.

## 8. Verify (the acceptance bar)

```bash
npm run typecheck
npm test
paseo plugin install /absolute/path/to/plugin   # --id <runtime-id> to keep the ID
paseo plugin ls <id>   # STATUS running, ENABLED yes, ERROR empty
paseo plugin reload <id>   # after every source change
paseo plugin logs <id>
```

Before publishing, `npm pack --dry-run --ignore-scripts` — the packed files must include the manifest, entries, `client/`, `server/`, `shared/`, assets, and the lock. Call every registration remover twice; the second call must be a no-op.

Then in the app on the target host: open the contribution (Command Center Cmd/Ctrl+K, `/` in the composer, Settings > Sidebar for sidebar views), run the RPC/hook, check the error state, resize to a compact window, switch to a dark theme, and for timeline work watch the item while it streams. A failed reload stays failed: read the load error in `paseo plugin ls` + `paseo plugin logs`, fix, reload.

Trust: plugins are unsandboxed trusted code. Global switch = root `pluginsEnabled` in `<daemon home>/config.json` (missing = false); ask the user before enabling, then `paseo reload --json` and confirm `appliedPaths` contains it. Never edit inside a git/npm/registry managed install (SOURCE column shows `git:`, `npm:`, `owner/slug`): develop a clone outside the daemon home, `paseo plugin remove <id>` (asks the user first; it deletes saved settings), `paseo plugin install /abs/path --id <id>`.

Publishing: `OVERVIEW.md` beside `paseo-plugin.json`, in the npm package, ordered: what it does, how it works, setup (tokens/OS/Paseo versions), capabilities and data it sends. Plain facts, sentence case, no install commands (the validator rejects `paseo plugin add`/`npm install`/`npm i`), no badges, changelogs, marketing.

## 9. Review bar (what a strict reviewer approves)

The diff is: scaffold + one contribution per requirement + one test per non-trivial branch + `check.yml`. Nothing else.
- No unrequested abstractions, factories, interfaces with one implementation, settings screens, config for constants, shims, `TODO`s.
- Deleted, not commented out; no dead code, no unused deps; `@getpaseo/*` versions installed, no Paseo internals.
- `requirements.paseo` matches what the code uses; client code has no DOM; colors and compact layout present; cleanup function releases everything created.
- CI green (typecheck, tests, mobile audit), `paseo plugin ls` running, the UI matrix exercised. If a check cannot run (no phone, no remote host), say exactly what is unverified — never call an unexercised plugin "verified".
- No deprecated aliases: `server.on`/`server.before` → `addHook`; `openPanel` → `workspaceLayout`; `addSidebarItem` → header/footer items; `useRevealedText` → `<StreamedText>`; provider `settings` → `controls` + `providerOptions`; `SettingsGroup` → the settings kit.
- Prefix every agent metadata key with your plugin id; skip `untrusted` worktrees/forks in `worktree.create.after`; never block the daemon event loop with synchronous Node IO in server code.
