---
name: zxc-code-taste
description: Code style and architecture tastes. Use when writing any codes.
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

## Code Rules

1. use latest code syntax.