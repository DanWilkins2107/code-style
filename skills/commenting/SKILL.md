---
name: commenting
description: When to write code comments, and when to rename or delete instead. Use every time code is being written, edited or reviewed, with no exceptions.
---

# Commenting
Default to no comment. Code should say what it does through its names and structure.

## Rename, don't explain
A comment explaining what a name means is a sign to change the name instead.

```ts
// Bad
/** The side being played, which isn't always the repertoire's. */
side: Side

// Good
sideToPlay: Side
```

A longer name is fine, see Naming in `code-cutting`.

## Don't write
- Comments on top of functions, hooks, components or helpers. If one seems needed, fix the name or split the function.
- Comments that restate the code next to them.

## Do write
- A why that matters and the code can't say, e.g. a workaround, or two places that must stay in sync. Put it inside the function, beside the line it explains.

## Keep
- TODOs
- Markers that tools read, or that give a required reason, e.g. lint ignores
- `// Given`, `// When`, `// Then` in tests
