---
name: zxc-pr
description: Generate info for pr.
disable-model-invocation: true
---

## Prepare

Check the `excalidraw-diagram` skill exist.

> If not exist, give those commands to user, ask for choose: 
> 1. `npx skills add https://github.com/coleam00/excalidraw-diagram-skill --skill excalidraw-diagram` for project.
> 2. `npx skills add https://github.com/coleam00/excalidraw-diagram-skill --skill excalidraw-diagram -g` for global.
> Notice, don't run those commands by yourself.


### Process

Read the changes of this PR firstly.

1. use `excalidraw-diagram` skill to generate a architecture image about this PR for the reviewer.
> - use chinese in diagram.
> - Clear execution relation.
> - Contain all main changes.

2. Give a PR title (use english only)
> A few words to summary the feature or this PR.

3. Give a PR description.
> Make content simple and completely. The language should match the current language of user. The Content must include at least:
> 1. main change
