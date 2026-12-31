---
name: deep-research
description: Multi-source deep investigation of a broad question — decomposed into sub-questions, cross-checked against primary sources, delivered as a structured report with sub-question coverage, contradictions, and confidence levels. Use for "deep dive", "thoroughly investigate", "full picture of X", "compare X across Y", or when a question decomposes into 3+ independent sub-questions. Quick single-fact lookups should use the research skill instead.
---

Spin up a **single background agent** to run the investigation, so you keep working while it reads. Deep research is not a longer version of the `research` skill: it is one thorough agent under a strict protocol. If the question is a single-fact lookup, use `research` instead. If the topic is too ambiguous to decompose into sub-questions, ask the user before spinning up the agent — never guess the scope.

## Protocol for the agent

1. **Decompose first.** Enumerate 4–8 sub-questions whose union covers the topic; this checklist is the agent's contract. Every entry must end with a status: answered, partial, or unreachable.
2. **Research each sub-question against primary sources only** — official docs, specs, source code, release notes, PR/commit history, papers (arXiv), model cards. Not secondary write-ups. Follow every claim back to the source that owns it.
   - Web: `web_search` for discovery, `web_fetch` for reading; `browser` only for JS-rendered pages.
   - Local: prefer existing checkouts (e.g. `/home/gwelican/git/llama.cpp`, `/home/gwelican/beellama.cpp`) via `grep`/`read`; fetch the remote repo if absent locally.
   - Quote published benchmark numbers with their source; never re-run benchmarks or experiments as part of the research.
3. **Cross-check load-bearing conclusions.** Every conclusion the final answer depends on needs ≥2 independent sources, or 1 primary source plus an explicit low-confidence flag. When sources disagree, record both sides — never pick silently.
4. **Self-critique, max 2 rounds.** Re-read the draft against the sub-question checklist: fill coverage gaps, downgrade claims that don't hold up, mark unreachable sub-questions with the reason. Never invent content to close a gap.

## Report

Single Markdown file at `docs/<YYYY-MM>/<YYYY-MM-DD>-<topic>-research.md`, following the existing research-note convention:

1. `# <topic>` title
2. Meta line: `> Author: AI assistant | Date: <YYYY-MM-DD> | Source: primary sources only — <source families>`
3. `## TL;DR / Key findings` — bolded conclusions, each with per-claim inline citations (`[file:line](#)` for local files; arXiv/PR/commit links for web). Assign each load-bearing conclusion a confidence level (high / medium / low).
4. `## Sub-questions` — the checklist with status (answered / partial / unreachable) and a pointer to the section that answers each.
5. Thematic `##` sections (prose plus tables where data is tabular).
6. `## Contradictions` — claims where sources disagree, each side cited. State "none found" when empty.
7. `## Open questions` — what remains unresolved and why. State "none" when empty.
8. Numbered source list at the end.

- If a prior note covers part of the topic, link to it; reference, do not re-derive.
- When done, tell the user the file path and a 3–5 line summary of the headline findings.
