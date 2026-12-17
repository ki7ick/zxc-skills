<div align="center">

# zxc-skills

**一组面向 AI 编程 Agent 的可复用工程化 Skill —— 工程化协作，拒绝 Vibe Coding。**

[English README](README.md)

</div>

![zxc-skills AI 编程 Agent 工程工作流](assets/workflow-overview-zh.svg)

## 为什么做 zxc-skills？

与其把一个模糊的想法直接丢给 AI 编程 Agent 让它埋头写代码，`zxc-skills` 把开发拆解成一套克制、可复用的工程闭环：

1. **先对齐需求，再谈设计** —— 动代码前先探索代码库、逐个追问盲点与边界条件，拒绝猜测。
2. **先比选方案，再写代码** —— 给出可行方案的优缺点对比与推荐，确认后再输出精简实施计划。
3. **有品味地写代码** —— 拒绝过度抽象和过早抽离微函数，保持逻辑内聚与线性可读。
4. **多视角并行审查** —— 一键拉起 3 个并行子 Agent，分别把关业务逻辑、测试与浏览器实测、代码规范。
5. **干净归档与交付** —— 归档需求与计划文档，并生成便于 Reviewer 理解的 PR 架构图与说明。

---

## 快速开始

查看可用的 Skills：

```bash
npx skills add ki7ick/zxc-skills --list
```

安装：

```bash
npx skills add ki7ick/zxc-skills
```

更新：

```bash
# 更新已安装的 Skills
npx skills update --source ki7ick/zxc-skills

# 更新并发现仓库中新增的 Skills
npx skills update --source ki7ick/zxc-skills --discover
```

---

## Skills 一览

### 工程工作流（Workflow Skills）

| 阶段 | Skill | 触发方式 | 核心作用 | 产物 / 输出 |
| :--- | :--- | :---: | :--- | :--- |
| **01 · 需求澄清** | [`zxc-chisel-spec`](skills/engineering/zxc-chisel-spec/SKILL.md) | 自动 / 手动 | 先探索代码库，再逐个决策深入追问，暴露需求缺口、矛盾与行业盲点，不凭空猜测。 | `.zxc/in-progress/spec-<slug>.md` |
| **02 · 方案设计** | [`zxc-forge-plan`](skills/engineering/zxc-forge-plan/SKILL.md) | 自动 / 手动 | 提出可行方案（优缺点 + 推荐），待确认后生成包含改动范围、调用链与代码骨架的精简计划。 | `.zxc/in-progress/plan-<slug>.md` |
| **03 · 计划执行** | [`zxc-exec-plan`](skills/engineering/zxc-exec-plan/SKILL.md) | 手动 | 严格遵循 [`zxc-code-taste`](skills/engineering/zxc-code-taste/SKILL.md) 执行已确认的实施计划。 | 代码实现 + 测试 |
| **04 · 多维审查** | [`zxc-code-review`](skills/engineering/zxc-code-review/SKILL.md) | 自动 / 手动 | 锚定基准点（commit / branch / tag / merge-base），并行启动 **3 个子 Agent** 分别审查：业务逻辑与边界、测试与浏览器实测、代码架构与命名规范。 | 汇总审查报告 |
| **05 · 任务归档** | [`zxc-archive-task`](skills/engineering/zxc-archive-task/SKILL.md) | 自动 / 手动 | 检查实际实现是否与计划存在偏差，确认后将已完成的 spec 与 plan 归档。 | `.zxc/completed/` |
| **05 · PR 交付** | [`zxc-pr`](skills/engineering/zxc-pr/SKILL.md) | 手动 | 读取当前 PR 改动，调用 `excalidraw-diagram` 生成中文架构图，并输出英文 PR 标题与精简描述。 | PR 架构图 + 标题 + 描述 |

> **关于触发方式：** 标注为 **手动** 的 Skill 设置了 `disable-model-invocation: true`，Agent 不会擅自触发，只在你明确调用时执行（例如确认完计划再执行，或准备提 PR 时再生成 PR 资料）。

### 全程生效的工程规范（Always-On Guardrails）

| Skill | 适用场景 | 核心约束 |
| :--- | :--- | :--- |
| [`zxc-code-taste`](skills/engineering/zxc-code-taste/SKILL.md) | 编写与重构代码 | 避免过度抽象与过早抽离微函数，重视内聚与线性可读性；内置 [TypeScript](skills/engineering/zxc-code-taste/lan/ts.md)、[React](skills/engineering/zxc-code-taste/lan/react.md) 与 [通用](skills/engineering/zxc-code-taste/lan/common.md) 规范。 |
| [`zxc-git-taste`](skills/engineering/zxc-git-taste/SKILL.md) | Git 操作 | 统一英文命名规范：**Commit**（`<type>(<scope>): <subject>`）、**分支名**（`<type>/<kebab-case-topic>`）、**PR 标题**（`<type>: <summary>`）。 |

---

## 典型使用流程

所有 Spec 和 Plan 文档都沉淀在项目的 `.zxc/` 目录中，即使切换全新的 Agent 对话线程也能无缝交接，不背负冗长的历史上下文：

```text
.zxc/
├── in-progress/
│   ├── spec-lessons-share.md   # 1. 由 zxc-chisel-spec 生成
│   └── plan-lessons-share.md   # 2. 由 zxc-forge-plan 生成
└── completed/
    ├── spec-lessons-share.md   # 5. 由 zxc-archive-task 归档
    └── plan-lessons-share.md
```

**一次完整的开发协作：**

1. **澄清需求** —— 抛出初步想法，`zxc-chisel-spec` 先读代码再追问，确认后输出 `.zxc/in-progress/spec-xxx.md`。
2. **敲定方案** —— 把 spec 交给 `zxc-forge-plan`（可新开线程），对比方案后确认 `.zxc/in-progress/plan-xxx.md`。
3. **落地实现** —— 手动调用 `zxc-exec-plan`，在 `zxc-code-taste` 的约束下完成编码。
4. **并行审查** —— 对 Agent 说「review since main」触发 `zxc-code-review`，3 个子 Agent 并行排查逻辑、测试/页面效果与代码风格。
5. **归档提 PR** —— 用 `zxc-archive-task` 将文档移入 `.zxc/completed/`，再手动调用 `zxc-pr` 一键生成 PR 架构图、标题与说明。

---

## 可选依赖

- **`zxc-pr` + Excalidraw 架构图**：`zxc-pr` 会借助 [`excalidraw-diagram`](https://github.com/coleam00/excalidraw-diagram-skill) Skill 为 Reviewer 生成改动架构图。如果本地未安装，`zxc-pr` 会自动给出项目级/全局安装命令供你选择。

## 仓库结构

```text
zxc-skills/
├── skills/
│   ├── engineering/   # 当前主力使用的工程化 Skills
│   └── in-progress/   # 孵化中的实验性 Skills
└── deprecated/        # 已废弃的历史 Skills（仅作留档参考）
```
