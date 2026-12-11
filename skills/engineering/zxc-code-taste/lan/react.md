# React Code Style Taste

## Case 1: Conditional Expressions

Do not use "? : " for a complex condition. Example:

```tsx
// bad
let iconComponent = onClick ? (
  <button type="button" className={cls} onClick={onClick}>
    {component}
  </button>
) : (
  <div className={cls}>{component}</div>
);

// good 1
let iconComponent;
if (onClick) {
  iconComponent = (
    <button type="button" className={cls} onClick={onClick}>
      {component}
    </button>
  );
} else {
  iconComponent = <div className={cls}>{component}</div>;
}

// good 2
let iconComponent = <div className={cls}>{component}</div>;
if (onClick) {
  iconComponent = (
    <button type="button" className={cls} onClick={onClick}>
      {component}
    </button>
  );
}

// ok - single line, simple values
const label = task ? task.type : "unknown";
```

## Case 2: Event Handlers in JSX

Do not define multi-statement handlers inline in JSX; extract them into named functions defined above the return. A single-statement inline arrow is acceptable.

```tsx
// bad
function TaskList() {
  return (
    <Table
      // ...
      handleChange={({page}) => {
        setPage(page);
        if (xxx) {
          doSomething();
        }
      }}
    />
  )
}

// good
function TaskList() {
  // handler name should clearly indicate its purpose
  const handleTableChange = ({page}: {page: number}) => {
    setPage(page);
    if (xxx) {
      doSomething();
    }
  };
  return (
    <Table
      // ...
      handleChange={handleTableChange}
    />
  )
}
```