<div align="center">

# zxc-skills

**A collection of reusable engineering skills for AI coding agents — structured engineering, not vibe coding.**

[中文说明](README.zh-CN.md)

</div>

![zxc-skills Engineering Workflow](assets/workflow-overview.svg)

## Why zxc-skills?

Instead of letting an AI coding agent jump straight into writing code from a vague prompt, `zxc-skills` breaks development into a disciplined, repeatable engineering loop:

1. **Clarify before designing** — interrogate ambiguous requirements and surface edge cases before touching code.
2. **Design before coding** — compare viable options with trade-offs and lock in a concise plan.
3. **Code with taste** — avoid over-abstraction, keep logic cohesive and linearly readable.
4. **Review from multiple angles** — spin up 3 parallel sub-agents covering business logic, tests/browser validation, and code standards.
5. **Archive & ship cleanly** — archive specs/plans and generate reviewer-friendly PR materials.

---

## Quick Start

List available skills:

```bash
npx skills add ki7ick/zxc-skills --list
```

Install:

```bash
npx skills add ki7ick/zxc-skills
```

Update:

```bash
# Update installed skills
npx skills update --source ki7ick/zxc-skills

# Update and discover newly added skills
npx skills update --source ki7ick/zxc-skills --discover
```

---

## Skills Overview

### Engineering Workflow

| Stage | Skill | Trigger | What It Does | Artifact / Output |
| :--- | :--- | :---: | :--- | :--- |
| **01 · Spec** | [`zxc-chisel-spec`](skills/engineering/zxc-chisel-spec/SKILL.md) | Auto / Manual | Explores the codebase first, interviews you one decision at a time to uncover gaps & edge cases, and never guesses. | `.zxc/in-progress/spec-<slug>.md` |
| **02 · Plan** | [`zxc-forge-plan`](skills/engineering/zxc-forge-plan/SKILL.md) | Auto / Manual | Proposes viable approaches (pros/cons + recommendation), waits for confirmation, then writes a concise plan with diffs & skeletons. | `.zxc/in-progress/plan-<slug>.md` |
| **03 · Build** | [`zxc-exec-plan`](skills/engineering/zxc-exec-plan/SKILL.md) | Manual | Executes a confirmed plan while strictly applying [`zxc-code-taste`](skills/engineering/zxc-code-taste/SKILL.md). | Implementation + Tests |
| **04 · Review** | [`zxc-code-review`](skills/engineering/zxc-code-review/SKILL.md) | Auto / Manual | Pins a baseline (commit, branch, tag, or merge-base) and spawns **3 parallel sub-agents**: business logic & edge cases, tests & browser validation, and code standards. | Aggregated Review Report |
| **05 · Archive** | [`zxc-archive-task`](skills/engineering/zxc-archive-task/SKILL.md) | Auto / Manual | Checks whether implementation diverged from the plan, then archives finished specs and plans. | `.zxc/completed/` |
| **05 · Ship** | [`zxc-pr`](skills/engineering/zxc-pr/SKILL.md) | Manual | Reads PR changes and generates an architecture diagram (via `excalidraw-diagram`), an English PR title, and a concise PR description. | PR Diagram + Title + Description |

> **Note on Trigger:** Skills marked **Manual** set `disable-model-invocation: true`, meaning the agent won't invoke them on its own — you invoke them explicitly when you're ready to execute or open a PR.

### Always-On Guardrails

| Skill | Scope | Key Principles |
| :--- | :--- | :--- |
| [`zxc-code-taste`](skills/engineering/zxc-code-taste/SKILL.md) | Writing & refactoring code | Avoid over-abstraction and premature micro-functions; prioritize cohesive, linear readability; includes language rules for [TypeScript](skills/engineering/zxc-code-taste/lan/ts.md), [React](skills/engineering/zxc-code-taste/lan/react.md), and [Common](skills/engineering/zxc-code-taste/lan/common.md). |
| [`zxc-git-taste`](skills/engineering/zxc-git-taste/SKILL.md) | Git operations | Standardized English conventions for **Commits** (`<type>(<scope>): <subject>`), **Branches** (`<type>/<kebab-case-topic>`), and **PR Titles** (`<type>: <summary>`). |

---

## How a Task Flows in Practice

Specs and plans live under `.zxc/`, making it easy to hand off cleanly across fresh agent threads without carrying stale conversation context:

```text
.zxc/
├── in-progress/
│   ├── spec-lessons-share.md   # 1. Written by zxc-chisel-spec
│   └── plan-lessons-share.md   # 2. Written by zxc-forge-plan
└── completed/
    ├── spec-lessons-share.md   # 5. Archived by zxc-archive-task
    └── plan-lessons-share.md
```

**Typical session:**

1. **Clarify** — Describe a rough idea; `zxc-chisel-spec` explores the repo, asks targeted questions, and writes `.zxc/in-progress/spec-xxx.md`.
2. **Plan** — Hand the spec to `zxc-forge-plan` (even in a fresh thread); compare design options and lock in `.zxc/in-progress/plan-xxx.md`.
3. **Implement** — Invoke `zxc-exec-plan` to implement the plan following `zxc-code-taste`.
4. **Review** — Ask the agent to *"review since main"* (`zxc-code-review`) to run 3 parallel checks on logic, tests/UI, and code cleanliness.
5. **Ship** — Run `zxc-archive-task` to move docs to `.zxc/completed/`, and invoke `zxc-pr` to generate the PR diagram, title, and summary.

---

## Optional Integration

- **`zxc-pr` + Excalidraw Diagrams**: `zxc-pr` uses the [`excalidraw-diagram`](https://github.com/coleam00/excalidraw-diagram-skill) skill to generate architecture diagrams for PR reviewers. If it isn't installed yet, `zxc-pr` will provide the exact install command for you to choose (project-level or global).

## Repository Layout

```text
zxc-skills/
├── skills/
│   ├── engineering/   # Active, production-ready skills
│   └── in-progress/   # Experimental skills under development
└── deprecated/        # Legacy skills kept for reference
```
