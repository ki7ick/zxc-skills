---
name: zxc-git-taste
description: Git naming conventions for commits, branches, and PR titles. Use for git operations such as commit, branch creation, and PR title generation.
---

## Rules

- Always use English.
- Follow these formats regardless of existing repo history.
- Types: `feat`, `fix`, `chore`, `docs`, `style`, `refactor`, `test`, `perf`, `build`, `ci`, `revert`.

## Formats

- **Commit**: `<type>(<scope>): <subject>` (scope optional; concise description)
- **Branch**: `<type>/<kebab-case-topic>` — lowercase, 2–4 words describing the change (not the ticket), no issue numbers or author names (e.g. `feat/tier-price-update`, `refactor/task-type`)
- **PR Title**: `<type>: <summary>` — concise summary covering all changed scope