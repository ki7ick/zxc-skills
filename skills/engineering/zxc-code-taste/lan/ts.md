# Typescript Code Style Taste

## Case 1: Conditional Expressions

Do not use "? : " for a complex condition. Example:

```ts
const label = task ? task.type : "unknown";
```

```ts
// bad
const matched = (name ?? "").toLowerCase().includes("zxc") || (content ? content.toLowerCase().includes("zxc") : false);

// good
let matched = false;
if (name) {
  matched = name.toLowerCase().includes("zxc");
} else if (content) {
  matched = content.toLowerCase().includes("zxc");
}
```

## Case 2: Return Statements

Return a named variable. Example:

```ts
// bad
function getTaskType(task: Task) {
  // ...
  const timestamp = xxx;
  return `${task.type} - ${timestamp}`;
}

// good
function getTaskType(task: Task) {
  // ...
  const timestamp = xxx;
  const taskType = `${task.type} - ${timestamp}`;
  return taskType;
}
```

## Case 3: Arrow Function Braces

Always add braces to arrow function.

```ts
// bad 
const openFilePicker = () => inputRef.current?.click();

// good
const openFilePicker = () => {
  inputRef.current?.click();
}
```

## Case 4: Early Return

Always use multi-line braces for early-return `if` statements.

```ts
// bad
function sampleWindow() {
  if (spanX === 0) return;

  matchedLayers += 1;
}

// good
function sampleWindow() {
  if (spanX === 0) {
    return;
  }

  matchedLayers += 1;
}
```