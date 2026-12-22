---
name: zxc-code-review
description: Review the changes since a fixed point((commit, branch, tag, or merge-base). Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to "review since X".
disable-model-invocation: true
---

## Process

1. Pin the fixed point

If user didn't specify a fixed point, ask for it.

2. Spawn three sub-agents in parallel

Issue three sub-agent calls together, in the foreground, and aggregate the reports they return.

Sub-agent responsibilities:

> 1. Review the business logic:
>   - Found bug, usually with edge case check.
> 2. Test and validate.
>   - Check the edge case of tests.
>   - Run tests.
>   - Validate in browser as a real user, and give the screenshot. (If it's unnecessary for this step, ask to user.)
> 3. Code standard
>   - Check architecture, is it clean or simple. Is some code over-design or over-abstraction.
>   - file name convention.
>   - variable name convention. 