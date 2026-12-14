---
name: zxc-forge-plan
description: Generate a executing plan. Use when giving a plan, design, refactoring proposal.
---


## Input

A `spec-xxx.md` in `.zxc/in-progress/`, or text from user.

## Output

A executing plan document.
- name: `plan-xxx.md`(like: `plan-lessons-share.md`, `xxx` is a short description of the requirements. If input is `spec-xxx.md`, same as it's `xxx`).
- location: `.zxc/in-progress/plan-xxx.md` in project root directory.


Must include at least:

1. scope(code, domain)
2. architecture chain(briefly describe the key call relationships.)
3. core function skeleton(purpose)


## Process

1. explore codebase
2. give a executing plan document
3. communicate with user(listen feedback, confusion, and adjust the plan)

## Rules

1. not a completely implement, usually be code-structure changes.
2. make content clear and simple, remove irrelevant content.
3. usually avoid excessive defensive design, make logic simple & strong.

come content templates likes:

**Changes between the present**:

```diff
	 export async function addTask(taskArgs: AddTaskArgs) {
+   const name = await generateTaskName(taskArgs.taskType);

		return tx.task.create({
			data: {
				task_type: taskArgs.taskType,
+       name,
			},
		});
	}
```

**Function skeleton**
```ts
// Example: show only the key flow
export async function generateTaskName(taskId) {
  const task = 'xxx'; // get task from dbt, resolve by `getTaskPlanInfo`, ...
  const content = createTaskNameContent(task);
	await saveNameSnapshot(content);
  // do something else
	return generateByTimestamp();
}
```