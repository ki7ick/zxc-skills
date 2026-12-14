---
name: zxc-git-taste
description: Git related tastes. Use when git related operations(like git commit, git checkout, PR title, ...).
---

## Guidelines

### Git Commit Convention

Standard format for commit messages:

```
<type>(scope): <subject>
```

`type`, `scope`, `subject` should use english.

**Follow this format rather than the existing history**.

Where:
- `type` is the type of change (e.g., feat, fix, chore)
- `subject` is a short description of the changes

Common `type` values include:
- `feat`: A new feature
- `fix`: A bug fix
- `chore`: Routine tasks or maintenance
- `docs`: Documentation changes
- `style`: Code style changes (formatting, linting, etc.)
- `refactor`: Code refactoring without changing functionality
- `test`: Adding or updating tests
- `perf`: Performance improvements
- `build`: Changes that affect the build system or external dependencies
- `ci`: Changes to CI configuration files and scripts
- `revert`: Reverting a previous commit

### Git Branch Convention

New branches use the same `type` vocabulary as commits:

```
<type>/<kebab-case-topic>
```

- lowercase kebab-case, 2–4 words, describing the change rather than the ticket
- no issue numbers or author names
- e.g: `feat/tier-price-update`, `refactor/task-type`

### PR Title Convention

Standard format for PR title:

```
<type>: <summary>
```

`type`, `summary` should use english.

where:
- `type` is the type of change (e.g., feat, fix, chore)
- `summary` is a short description of the changes, but must include all changed scope.