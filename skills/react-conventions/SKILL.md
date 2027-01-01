---
name: react-conventions
description: React conventions for components, props and hooks. Use whenever writing, editing or reviewing React code.
---

# React conventions

## `useEffect` usage
- `useEffect` usage should be minimal and isolated, as much as possible.
- It is sometimes necessary to use for a side-effect, but is often overused.
- Where it's possible to do things outside of side-effects, prefer that.
- If you're having a `useEffect` with multiple dependencies that's a clear sign for a refactor.
- Always try and move as much of the `useEffect` as possible into a `useEffectEvent`.
- Side-effects are inherently complex - we don't need to add more.

## Union-shaped props
When adding union-shaped props, consider whether we should instead use multiple functions or components.
