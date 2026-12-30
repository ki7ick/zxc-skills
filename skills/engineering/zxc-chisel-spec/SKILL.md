---
name: zxc-chisel-spec
description: Clarify requirements by uncovering gaps, contradictions, and ambiguities, then optionally produce a spec for downstream handoff. Use when receiving a new, ambiguous, or non-trivial requirement.
disable-model-invocation: true
---

## Goal

Turn a raw requirement into a shared understanding by uncovering gaps, contradictions, and ambiguities.

## Process

1. Explore the codebase first.
2. Interview the user relentlessly until you reach a shared understanding.
3. Once confirmed, ask whether to write the spec (for downstream handoff to another agent).

## Rules

1. Stick to facts; never guess.
2. Surface unmentioned industry practices and blind spots.
3. Deep-dive one decision at a time.
4. Never edit code; only write the spec file if the user agrees.

## Output

A brief, self-contained business spec for another agent in a fresh thread — short points, not a formal PRD, no code or implementation details.

- Path: `.zxc/in-progress/spec-xxx.md` (e.g. `spec-lessons-share.md`)
- Minimal sections (omit any that don't apply):
  - Background (the "why")
  - Goal / Behavior
  - Constraints & Edge Cases
  - Non-Goals