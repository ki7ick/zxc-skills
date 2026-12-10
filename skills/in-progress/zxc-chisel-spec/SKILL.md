---
name: zxc-chisel-spec
description: Identify the user's requirements, find any errors, deficiency or ambiguities, finally give a document(optionally for user). Use when receiving a requirement.
metadata:
  internal: true
---

## Purpose

1. Identify the user's requirements, deficiency or ambiguities.
2. Give a document(optionally by asking the user, tell the user the purpose of this document).

## Input

User's requirements.

## Output

A document of a shared understanding.

> Make sure the content completely, to using by other agent when leave this chat thread.

- name: `spec-xxx.md`(like: `spec-lessons-share.md`, `xxx` is a short description of the requirements.)
- location: `.zxc/in-progress/spec-xxx.md` in project root directory.

## Process

1. Interview the user relentlessly until you reach a shared understanding.


## Rules

1. Respect the facts, never use a guess.
2. If there is something you consider industry experience and the user hasn't mentioned it, ask them about it.
3. Do not act on it until the user confirms you have reached a shared understanding.
4. Just explore and ask, do not edit unless generate the output document(`.zxc/in-progress/spec-xxx.md`).