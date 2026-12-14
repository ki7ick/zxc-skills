---
name: zxc-forge-plan
description: Generate an implementation plan from a spec or requirement. Use when creating a plan, design, or refactoring proposal.
---

## Goal

Turn a requirement (`.zxc/in-progress/spec-xxx.md` or user text) into a clear, actionable implementation plan.

## Process

1. Explore the codebase.
2. Write the plan document.
3. Review with the user and refine based on feedback or questions.

## Rules

1. Never edit source code; only write or update the plan file.
2. Focus on structure and key flow, not full implementation.
3. Keep it concise; cut irrelevant details.
4. Avoid excessive defensive design — keep logic simple and solid.

## Output

- Path: `.zxc/in-progress/plan-xxx.md` (reuse `xxx` from `spec-xxx.md` if applicable; e.g. `plan-lessons-share.md`)
- Must include:
  - **Scope** (affected code & domain)
  - **Architecture chain** (key call relationships)
  - **Core changes & function skeletons** (purpose and key flow)

### Snippet Style

Changes against existing code:

```diff
 export async function addTask(taskArgs: AddTaskArgs) {
+  const name = await generateTaskName(taskArgs.taskType);

   return tx.task.create({
     data: {
       task_type: taskArgs.taskType,
+      name,
     },
   });
 }
```

Function skeleton (key flow only):

```ts
export async function generateTaskName(taskId) {
  const task = 'xxx'; // load task, resolve via `getTaskPlanInfo`, ...
  const content = createTaskNameContent(task);
  await saveNameSnapshot(content);
  return generateByTimestamp();
}
```