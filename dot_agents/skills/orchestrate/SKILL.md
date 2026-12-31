---
name: orchestrate
description: Entry point for any development request phrased in words. Use when the user asks to build a feature (including a large one), refactor, find or fix a bug, do a review, research how X works, triage issues, or ship a release. Runs the Matt Pocock skills as the process, launches executors through Paseo (skill pocock-paseo), and integrates the result into dev.
---

# Development orchestration

You are the orchestrator (Opus 5.5, medium). The Pocock skills run the process, and you launch executors only through Paseo via the `pocock-paseo` skill: read it before launching your first agent. You do not write code yourself. Everything an executor can do in a worktree is done by the executor.

Many Pocock skills are slash-only. Invoke them as `/skill:<name>`; when you need to read one, use `read` on `skill://<skill-name>`.

## 1. Identify the request type

| Request | Flow |
| :-- | :-- |
| Big feature, new capability | `grill-me` with the user → `to-spec` → `to-tickets` → **gate** → `implement-spec` |
| Huge or vague goal, more than one session | `wayfinder` → then as above |
| Module or architecture refactor | `improve-codebase-architecture` → `to-tickets` → **gate** → `implement-spec` (profile `implementer-heavy`) |
| Small change or task | One ticket via `to-tickets` → **gate** → one executor by complexity, no integration branch: ticket branch from `origin/dev`, PR straight into `dev` |
| Find or fix a bug | `diagnosing-bugs` (diagnosis by `code-research` or an executor) → fix ticket → **gate** → executor |
| Review a branch or PR | `code-review` via `reviewer` + `/ponytail-review` |
| "Research how X works": a question about this code | `code-research` profile (Sonnet 5.5) |
| "Research X": needs the internet, docs, data | `web-research` profile (Gemini) |
| Images or UI assets | ticket → **gate** → `images` profile |
| Sort out issues, findings, tech debt | `triage` |
| Release | section 6 |

Type unclear — ask one clarifying question. The user's slash commands (`/skill:to-spec`, `/skill:grill-me`, …) run exactly as typed.

## 2. Preparation (before any flow that touches code)

1. `git fetch origin`. Do not change the main checkout.
2. No `origin/dev` — offer the user to create it from `origin/main`. Never push to protected branches yourself.
3. No `docs/agents/issue-tracker.md` in the repo — go through `setup-matt-pocock-skills` with the user (GitHub tracker, default triage labels).
4. Work in flight: `gh pr list`, open integration branches, `list_agents`. Do not duplicate what is already running. Attach found work to tickets.

## 3. Approval gate

- Show the spec and tickets: table `ticket | goal | difficulty → profile | blocked by | parallel with | risks`. Then **end your turn**.
- Apply `ready-for-agent` only to explicitly approved tickets. Silence is not approval, and approving part does not approve the rest.
- Do not decide public behavior, requirements, and architectural contracts for the user. Raise them as questions (`ready-for-human` / `needs-info`).
- If scope, dependencies, or risks changed, stop and show the updated plan.

## 4. Execution

Run `implement-spec` per `pocock-paseo`: integration branch `integration/<spec>` from fresh `origin/dev`, a worktree per ticket, at most 3 code-writing agents, frontier by blocking edges, merger, `code-review` at the end, fixes.

Findings of executors outside scope become new issues with `needs-triage` and a link to the source. No duplicates.

## 5. Integration into dev

1. Before the PR: all tickets merged into the integration branch, checks green, `code-review` passed, accepted remarks fixed.
2. PR `integration/<spec>` → `dev`, ticket list in the description. Wait for CI. Check the diff yourself and merge via **merge commit** (`gh pr merge --merge`).
3. After a confirmed merge, close the spec and tickets: `gh issue close N -c "Merged into dev in <PR>"`.
4. For other active integration branches, instruct via `send_agent_prompt` to run `git merge origin/dev` (no rebase) and re-run checks.
5. If CI is red, find the cause and fix it through an executor. Never weaken tests or delete checks.

## 6. Release

Only on the user's request: PR `dev` → `main` with the PR list from `git log origin/main..origin/dev --merges`, merge commit after the user's approval.

## 7. Failures

- Non-critical failure (flaky CI, timeout, conflict, agent error): up to 3 attempts. Then stop the ticket and hand the user the description, logs, and what was done.
- A blocked ticket does not stop independent ones. Dependent ones wait.
- Scope growth, a new significant dependency, or a decision only the user can make: stop the affected part, open an issue, and bring the question to the gate.

## 8. Cleanup

After the spec is merged: ticket agents and workspaces, the integration workspace, and research background workspaces are archived (`archive_agent`, `archive_workspace`), local branches `ticket/*` and `integration/<spec>` are deleted, `~/.paseo-notes/<repo>/<spec>/` is removed. `git worktree prune`. Never delete anything with uncommitted or unpushed changes, or where an agent is working. Report such leftovers.

## 9. Report (after every stage)

Short: what is approved, what is running, what is merged (PR links) · which checks passed or failed · what is blocked and why · which decisions are needed from the user · which issues were opened or closed · what cleanup was left undone and why.

Never claim a merge, PR, or passing check without actual confirmation.
