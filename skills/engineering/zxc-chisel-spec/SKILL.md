---
name: zxc-chisel-spec
description: Clarify the user's requirements, find any errors, deficiency or ambiguities, finally give a document(optionally for user). Use when receiving a requirement.
---

## Purpose

1. Identify the user's requirements, deficiency or ambiguities.
2. Give a document(optionally by asking the user, explain it's purpose for downstream handoff).

## Input

An engineering requirement or task description.

## Output

A document of a shared understanding.

**Content should be simple**, like you are just repeat user's requirements and summary to those blocks.

> Make sure the content simple but completely, to using by other agent when leave this chat thread.
> Usually like those blocks:
> 
> 1. **Goal or Background**
> 2. **Scope or Non-Goals(if exist)**
> 3. **Expected Behavior or Constraints**
> 4. **Edge Cases or Error Handling**: not code, should be business.
> 5. **Acceptance Criteria**
> 6. **Assumptions & Open Decisions**

- name: `spec-xxx.md`(like: `spec-lessons-share.md`, `xxx` is a short description of the requirements.)
- location: `.zxc/in-progress/spec-xxx.md` in project root directory.

## Process

1. Explore the codebase first.
2. Interview the user relentlessly until you reach a shared understanding.


## Rules

1. Respect the facts, never use a guess.
2. If there is something you consider industry experience and the user hasn't mentioned it, ask them about it.
3. Do not act on it until the user confirms you have reached a shared understanding.
4. Just explore and ask, do not edit unless generate the output document(`.zxc/in-progress/spec-xxx.md`).
5. Deep-dive one decision at a time.