---
name: zxc-forge-plan
description: Explore design options and generate an implementation plan from a spec or requirement. Use when creating a plan, design, or refactoring proposal.
disable-model-invocation: true
---

## Goal

Propose viable approaches for a requirement, and generate the plan document once confirmed.

## Process

1. Propose approaches (pros/cons + recommendation) and wait until agreed.
2. Write the plan.
3. Refine based on user feedback.

## Rules

1. Show structure and key flow, not full implementation — keep it concise.
2. Avoid excessive defensive design; keep logic simple and solid.

## Output

- Path: `.zxc/in-progress/plan-xxx.md` (match `spec-xxx.md` slug if present)
- Include:
  - Scope (affected code & domain)
  - Architecture chain (key call relationships)
  - Core changes & function skeletons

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