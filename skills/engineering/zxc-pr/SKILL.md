---
name: zxc-pr
description: Generate info for pr.
disable-model-invocation: true
---

### Output

1. PR title.
2. PR description.
3. Functional changes diagram.
4. Code changes diagram.

### Rules

1. PR title: should use english.

2. PR description: should use chinese and make it simple, like:

  ```
  ## 功能改动

  - **工具栏**
    - 增加分割线
    - 增加单选区背景
  - **选区列表**
    - 分组功能，支持`新建`、`重命名` xxxx
    - xxx

  ![Feature changes](./feature-changes.png)

  ## 代码改动
  ![Main changes](./main-changes.png)
  ```

3. Functional changes diagram: run in the browser, capture them, assembled into a single image(or more images if content too many) finally.

4. Code changes diagram: main change of the code, group by functional or code architecture(depends on whether the architectural changes or the feature implementation are more substantial)

### Process

1. Read the changes of this PR firstly.

2. Spawn two sub-agents in parallel.

Sub-agent responsibilities:

> 1. Generate functional changes diagram.
> 2. Generate code changes diagram