---
name: add-llama-swap-model
description: "Reusable procedure to add a new GGUF model (e.g. Qwen4-35B-A3B) to the stack: download task + model_downloads.py entry, shared.yaml sample macro, nexus.yaml lane (decide llama/maya/strata, dual/single, ctx, MTP/engram flags), reasoning from model card research, ask for ctx size. Matches existing conventions exactly. Full details and citations in the linked research MD."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-04T03:41:30.007Z
  updated: 2026-12-04T03:43:55.863Z
  sessions:
    - 01a23f1d-ad91-732e-8c9c-f6b929b638d0
  projects:
    - /var/mnt/storage/ai
---

# add-llama-swap-model

Reusable workflow for adding a new GGUF-based model to the llama-swap/OmniRouter stack on nexus (and Mac where applicable). Follow exactly; the live reference is Qwen4-35B-A3B (UD-Q4_K_XL dual llama.cpp @262144 ctx). Full research report with source citations and trust scoring: `research/2026-12-03-1942-new-model-setup-research.md`.

## 0. Source trust (from research)
- Repo files (AGENTS.md, config/*.yaml, scripts/*.py, mise/conf.d/*.toml): High — first-party, executable, guarded by tests.
- unsloth.ai/docs/models/qwen4.md + HF card: High — vendor primary (quant tables, flags, sampling, vision).
- llama.cpp PRs (e.g. #33626): High — upstream merged dates.
- Repo lane comments: Medium — internal fit math.

Conflicts noted in research §7 (quant starting point vs dual fit, name collision qwen4exp vs qwen4_moe, support timing).

## 1. Pipeline (exactly 5 surfaces, in order)
1. Download mapping: `scripts/model_downloads.py` (DOWNLOADS/REMOTE/REVISIONS + shard_key logic) + task in `mise/conf.d/download-model.toml`.
2. Config source: lane in `config/nexus.yaml` (canonical order: description, aliases, unlisted, ttl, cmdStop, cmd, capabilities, metadata; quoted thinking keys; comment block above) + `sample_*` in `config/shared.yaml` if needed.
3. Render + checks: `mise run config-gen` (fmt + `gen-config.py` self-checks: macro order, refs, set placement, boolean keys, env key).
4. OMP overrides: `mise run sync_profiles` (generates `~/.omp/agent/models.yml` from capabilities/metadata.thinking).
5. Docs: `docs/models/<family>.md` (+ README row, AGENTS.md section), research note in `research/`, Obsidian symlink.

Every edit to sources, never rendered `config.yaml`. llama-swap hot-reloads on mtime (2s).

## 2. Step-by-step (condensed checklist from research §8)
1. Read model card/guide (HF + unsloth docs): native ctx, sampling (thinking vs non), `reasoning_effort` levels, MTP/engram/PLE specifics, upstream support PR. Ask user: short name, HF repo, quant, desired ctx (explicit ask; 262144 if >=200k), vision?, dual/single?
2. Pick quant + ctx from fit math (weights + KV@ctx Q8 + buffers vs 24GB/dual; engram offloaded via mmap flags). Record decision in lane comment.
3. `config/nexus.yaml`: lane with canonical order, `cmdStop: ${podman_stop}`, macro (`llama_4090`/`llama_3090`/`llama_dual` or strata/maya container), one flag/line, `capabilities.context` == `--ctx-size`, `metadata.thinking` (tiers from card, default high, quoted keys), comment block above. No aliases. Dual = set-less (absent from singles factor); single-card = add to card's singles factor (`config/nexus.yaml:1358-1401`).
4. `config/shared.yaml`: `sample_<model>` tail (thinking-mode + MTP; non-thinking via request).
5. `scripts/model_downloads.py`: DOWNLOADS entry (shard -00001-of-N for multi-file quants); `mise/conf.d/download-model.toml` task (hf download --include, dir=/home/gwelican/ai/, HF_TOKEN); optional into `download-ai-models`.
6. Non-stock engine? Pinned source + Containerfile + `mise/conf.d/<engine>.toml` (prepare/check tasks; no on-demand setup).
7. Rebuild if needed (`mise run build` + `llama-container` / `daily-update`), `mise run config-gen`, `mise run sync_profiles`.
8. Docs + research note.
9. Bench/verify on request (park session model first to avoid eviction).

## 3. Key patterns & decisions (Qwen4 reference)
- Naming: lane ID = model ID (qwen4-35b-a3b-q4kxl); family-size-quant; dual no card suffix; single `-4090`/`-3090`.
- Engine: llama.cpp default (stock image after support PR); Strata only if family exists (qwen35moe/qwen4exp); Maya when speed beats llama.cpp (DSpark). Qwen4: llama.cpp (PR #33626, 2026-12-03).
- En/MTP: `--load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU` + `--spec-type draft-mtp --spec-draft-n-max 2` (built-in, no draft file).
- Split: `--split-mode layer` for dual.
- KV: rides `llama_server_np1` (q8_0, -ngl 99 disables auto-fit).
- OMP: `generate_omp_model_overrides.py` reads capabilities/metadata directly.
- Render aborts on: forward macro, missing ${PORT}, set violations, non-string bool keys, missing env key.

## 4. Edge cases
- New arch unsupported: note, require image rebuild.
- ctx/quant fit tight: drop to IQ3_XXS or 131k; use dual.
- Vision: `--mmproj` + in: [text, image].
- Gated HF: explicit HF_TOKEN.
- Testing user-owned (no auto bench).

Update this skill when new patterns appear (e.g. new engine family). Cite the research MD for full citations and §7 conflicts.
