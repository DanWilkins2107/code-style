# code-style

Claude Code plugin. Two skills that shape how Claude writes and talks.

- **caveman-style** — terse "smart caveman" responses. Drops articles, filler, hedging, pleasantries; keeps all technical terms. Always active.
- **code-cutting** — lazy senior-dev process. Climb a ladder (does it need to exist? already in codebase? native feature? existing dep? one line?) and stop at the first rung that holds. Minimal, non-over-engineered code.

## Install

Load for one session:

```
claude --plugin-dir /path/to/code-style
```

Or drop it under `~/.claude/skills/` to auto-load as `code-style@skills-dir`.

## Layout

```
.claude-plugin/plugin.json
skills/caveman-style/SKILL.md
skills/code-cutting/SKILL.md
```
