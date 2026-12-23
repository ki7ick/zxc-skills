---
name: zxc-code-taste
description: Code style and architecture tastes. Use when writing, modifying, or fixing code.
---


## Guidelines

To get completely code style tastes by language:

1. `typescript` language: `./lan/ts.md`
2. `react` language: `./lan/react.md`
3. common language: `./lan/common.md`

## Code Design Philosophy

### **Always avoid** over-abstraction and premature extraction of utility functions.

Appropriate abstraction is make sense, but should be carefully for avoid **over-abstraction**.

For those cases, you should be **carefully**:

1. Micro-functions.
2. Business meaning logic.

#### **Avoid extraction baseline**:

1. code and logic simple enough, extraction actually increases the cognitive load. Usually happens in business logic.
2. Terrible linear readability.
3. Logic can be cohesive.

### **Fix at the root cause**, not with band-aid patches.

Think from the overall architecture and data/state flow before changing code, rather than patching only the local symptom.

#### **Before changing code**:

1. Trace one layer up to locate the real root cause and check whether sibling logic shares the same broken assumption.
2. If a root-cause fix requires structural or cross-module changes, pause and present both the quick mitigation and the structural fix with trade-offs — never silently patch or unilaterally refactor.

## Code Rules

1. use latest code syntax.