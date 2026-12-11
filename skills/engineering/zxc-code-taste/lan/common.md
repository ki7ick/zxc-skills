# Common language Code Style Taste

Those code style taste used for most common languages.

## Variable naming

Do not use generic names for constants and functions; use descriptive names that indicate their purpose or business.

```
// bad
open
handleClick
spec
name
data
isLoading
error

// good
open => categoryFormOpen
handleClick => handleSubmit
spec => jobSpec
name => projectName
data => projects
isLoading => snapshotLoading
error => snapshotError
...

```