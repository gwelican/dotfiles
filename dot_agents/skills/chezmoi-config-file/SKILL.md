---
name: chezmoi-config-file
description: "Version an app config file in gwelican's chezmoi dotfiles repo: correct private_ prefix, check drift, commit and push."
---

Repo: source dir `~/.local/share/chezmoi`, remote `git@github.com:gwelican/dotfiles.git`, `pull.rebase=true`, pre-commit hooks defined but NOT installed in the source repo.

Steps for adding a config file so it stays versioned:

1. `chezmoi add <target>` — chezmoi derives the `private_` prefix from the *actual* target mode (dir 0700 → `private_...`, file 0600 → `private_...`), so `private_dot_config/<app>/private_config.toml` is normal; do not rename to match neighbours.
2. Verify no drift: `chezmoi managed <target>`, `chezmoi diff <target>`, `chezmoi status`.
3. Commit in the source dir with a plain lowercase message, e.g. `add tuios config: pgup scrolls the pane one page`.
4. Push: `git pull --rebase origin master && git push origin master` — the remote usually has renovate dependency-bump commits ahead, so a bare push is rejected.

For files the app rewrites itself (tuios, atuin, opencode, mise): the target drifts after any in-app setting change. Capture with
`chezmoi add --force <target> && git commit -m "..."`
and note that `chezmoi apply` will overwrite app-side edits. Don't write a `.tmpl` for cosmetic header comments or for hypothetical per-machine differences — add one only when a real per-machine split exists.
