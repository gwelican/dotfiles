---
name: paseo-genui-raw-fence-diagnosis
description: "Diagnose a valid ui fence in Paseo rendering as a raw markdown code block: the app-side clientExecution gate (apps =0.19.1), better-paseo transformer competition, the Follow-up view's own markdown, and the fixes."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-03T22:10:30.457Z
  updated: 2026-12-17T08:01:25.466Z
  sessions:
    - 01a23d28-2d7d-730b-af3a-2f77148d36fa
    - 01a282e1-1333-7749-8d8a-1e8e76c5a048
  projects:
    - /var/mnt/storage/ai
    - /var/home/gwelican/.paseo/worktrees/26wh45qt/i-have-issues-rendering-cards-with-the-followup
---

# Paseo genui raw fence diagnosis

Symptom: an agent reply containing a valid ```ui (or ```app) fence shows as a plain markdown code block in the Paseo app, with no error anywhere.

## Order of checks

1. **Is the fence valid?** Extract the fence from the reply and run the installed plugin's own `compile()` (`~/.paseo/plugins/genui/<id>/node_modules/paseo-plugin-genui/shared/core/index.ts`) and `segmentMessage()` (`shared/segment.ts`) — write the probe to /tmp and import by absolute path, never inside the plugin dir. Clean compile + `[text, fence(ui, complete)]` means the parser is innocent; stop blaming the model. The repo's `mise run paseo-cards -- --reply FILE` (gwelican/ai `scripts/paseo-cards.py`) does this plus every check below.
2. **Daemon side:** `paseo plugin ls --json` — genui `running` + `enabled`, `pluginsEnabled: true` in `~/.paseo/config.json`, and `requirements.paseo` <= daemon version (`paseo --version`). Daemon logs show zero plugin client-compile errors when this is fine.
3. **Transformer competition:** Paseo applies only the FIRST client-side timeline transformer that claims an `assistant_message`, in lexicographic `${serverId}/${pluginId}` order. `better-paseo` sorts before `genui` and claims every reply unless `assistantMarkdown` is off, or `liveUiReplies` is on and a ui/app fence is present. better-paseo 1.9.0 defaults `liveUiReplies: true` (`shared/preferences-settings.ts`), and the daemon stores it in `~/.paseo/plugin-settings/better-paseo/presentation.json` — check the file's value and mtime before blaming this. If false: Settings → Plugins → Better Paseo → Chat presentation → Messages → **Let genui render interactive replies** = On. `beautiful-chat` defers on genui fences, so it is not the culprit.
4. **App-side execution gate (apps >=0.19.1) — the usual cause once the daemon is clean.** The app bundle contains `clientExecution` strings; older apps (0.18.2) do not, so check the app version: `grep -o '"appVersion":"[0-9.]*"' ~/.paseo/daemon.log | sort | uniq -c`, and count `clientExecution` in the shipped web-ui bundle. Strings in the bundle: `promptTitle: "Allow plugin in this app?"`, `promptDescription: "This plugin runs unsandboxed code in Paseo and can reach your connected hosts. Only allow plugins you trust."`, `blockedTitle: "Blocked on this device"`, `surfaceBlocked: "App code for this plugin is blocked on this device."`, actions `Allow on this device` / `Block on this device`. Fix: Settings → Plugins → the plugin's row → **Allow on this device**.
5. **Renderer proof:** run `/genui-demo` in the composer. Daemon-appended rows bypass the client transform, so a live demo card + raw fenced reply = transform not running in this app; raw demo row too = the renderer/app code is missing.
6. **Signature table:**
   - "Plugin timeline item unavailable." → renderer/plugin missing on that host, not a transform problem.
   - Red "This UI couldn't be rendered" card → the spec failed to compile in the app.
   - "Building UI…" placeholder → fence unterminated while streaming.
   - `app` fence on a mobile client → source shown by design (desktop/browser only).
7. **Console strings in the app** (browser DevTools / webview): `[Plugins] Timeline transformer failed: <plugin>/<id>`, `[Plugins] Failed to evaluate <serverId>/<pluginId>`, `[Plugins] Timeline renderer schema failed`.
8. **App-side plugin load:** Settings → Plugins in the app itself (not the CLI): status, `requires Paseo` version diagnostic, genui client surfaces (Gen-UI Gallery sidebar item, its settings page, `/genui-demo`). Missing surfaces = client bundle/version gate failed.

## Raw fence only in a plugin's own view (chat renders fine)

If the fence renders live in the chat timeline and raw only inside a plugin view (e.g. the Follow-up sidebar/workspace view), the app is healthy: plugin views draw reply text with their own markdown and cannot see the chat's fence renderer.

- Follow-up 2.8.1 (`tomgrin10/paseo-follow-up`): reply text goes through `shared/markdown.ts` + `client/rich-text.tsx`, and a fenced block is drawn as a code block with Copy (`client/rich-text.tsx:63`, `shared/highlight.ts:137`). Its timeline transformers claim only `tool_call` and `user_message` (`client/chat.tsx:162,180`), so it never competes with genui on replies. Latest npm is 2.8.1, so a plugin update does not fix it.
- Cards in that view come from `follow_show_card`, blocks `text`, `media`, `table`, `facts`, `list`, `chart`, `files`, `code` (`shared/cards.ts` BLOCK_TYPES): Steps/Plan → `list` with `state`, Metrics → `facts`, number series → `chart`, logs → `code`, screenshots → `media`.
- Feasible upstream fix, using real exports: genui 0.3.3 exports the React Native component `SpecBlockView` (`paseo-plugin-genui/client/live-ui.tsx:399`) with props `{code, complete, stateKey, scope, send, openFile, playAudio, theme, compact, platform}`. A plugin that depends on `paseo-plugin-genui`, extracts fences from reply text, and renders `SpecBlockView` (send = its agent-send helper) shows live cards inside its own view, falling back to the current code block when the spec fails to compile.

## Notes

- `paseo plugin ls` reports the daemon-side subprocess only; rendering is client-side.
- **Old replies stay raw after the fix:** Paseo memoizes a transform result by source-item reference, so already-rendered raw rows do not re-render. Test with a fresh reply, not the one in the screenshot.
- A plugin row logging "Desktop/browser client ready" in `daemon.log` (e.g. paseo-workspace-organizer) proves app-side plugin loading works generally for that app — so a single plugin not rendering is per-plugin, not the app.
- The genui plugin has no app-side render toggle (settings gate autoInstructions/webLookups/extraFolders only).
- Full source-level walkthrough with `file:line` citations: `/var/mnt/storage/ai/research/2026-12-03-1407-genui-plugin-ui-rendering-research.md`.
