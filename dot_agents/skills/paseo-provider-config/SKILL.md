---
name: paseo-provider-config
description: "Add or disable Paseo coding-agent providers (omp, dsh, ACP adapters) via ~/.paseo/config.json without breaking the config schema."
x-omp-provenance:
  generator: learn
  created: 2026-12-02T00:54:11.182Z
  updated: 2026-12-02T00:54:11.182Z
  sessions:
    - 01a233fd-6bbb-713b-9201-0c200a0db8ef
  projects:
    - /home/gwelican/tmp
---

# Paseo provider config

Paseo provider settings live under `agents.providers` in `~/.paseo/config.json`. The CLI rejects dotted paths whose parent is a dynamic-key object (`agents.providers.<id>.enabled` → "Unknown configuration path"), so always read, merge, and write the whole `agents.providers` object:

```bash
P=$(jq -c '.agents.providers + {claude:{enabled:false},codex:{enabled:false}}' ~/.paseo/config.json)
paseo daemon config set agents.providers "$P"
```

Reload applies provider changes to future launches; no daemon restart is required (`restartRequiredPaths` stays empty).

Adding a custom ACP agent (stdio JSON-RPC):

```bash
P=$(jq -c '.agents.providers + {dsh:{extends:"acp",label:"DSH",command:["dsh","--profile","acp"]}}' ~/.paseo/config.json)
paseo daemon config set agents.providers "$P"
paseo provider diagnostic dsh --json   # resolved path, ACP spawn/initialize/session-new, status
```

Provider IDs must match `^[a-z][a-z0-9-]*$` and need `extends` + `label`. Verify with `paseo provider ls` (STATUS/ENABLED columns).

Remote daemon: Paseo binaries under `mise` are not on the non-interactive SSH PATH; use `~/.local/bin/mise exec -- paseo ...`. A password-protected daemon cannot be queried remotely without `?password=` in the `--host` URI — verify persisted config with `jq` over SSH instead.

Paseo's own host/origin allowlists, log permissions, and relay guidance: see the paseo-help skill and https://paseo.sh/docs/security.md
