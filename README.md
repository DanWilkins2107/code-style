# code-style

Claude Code plugin. Skills that shape how Claude writes and talks.

- **caveman-style** — terse "smart caveman" responses. Drops articles, filler, hedging, pleasantries; keeps all technical terms. Always active.
- **code-cutting** — lazy senior-dev process. Climb a ladder (does it need to exist? already in codebase? native feature? existing dep? one line?) and stop at the first rung that holds. Minimal, non-over-engineered code.
- **commenting** — when to write code comments. Rename rather than explain a name; comment only a why the code can't say.

## Install

From the marketplace (recommended):

```
/plugin marketplace add DanWilkins2107/code-style
/plugin install code-style@code-style
```

Update later with `/plugin marketplace update code-style`.

Or load for one session without installing:

```
claude --plugin-dir /path/to/code-style
```

## Layout

```
.claude-plugin/plugin.json
skills/caveman-style/SKILL.md
skills/code-cutting/SKILL.md
skills/commenting/SKILL.md
```
