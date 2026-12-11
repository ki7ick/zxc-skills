---
name: zxc-forge-plan
description: Generate a executing plan. Use when giving a plan, design, refactoring proposal.
---


## Input

A `spec-xxx.md` in `.zxc/in-progress/`, or text from user.

## Output

A executing plan document. Must include at least:

1. scope(code, domain)
2. architecture chain(briefly describe the key call relationships.)
3. core function skeleton(purpose)

- name: `plan-xxx.md`(like: `plan-lessons-share.md`, `xxx` is a short description of the requirements. If input is `spec-xxx.md`, same as it's `xxx`).
- location: `.zxc/in-progress/plan-xxx.md` in project root directory.


## Process

1. explore codebase
2. give a executing plan document
3. communicate with user(listen feedback, confusion, and adjust the plan)
