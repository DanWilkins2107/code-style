# code-style

Plugin for Claude Code and Codex. Skills that shape how your agent writes and talks.


## Install

### Claude Code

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

### Codex

```
codex plugin marketplace add DanWilkins2107/code-style
codex plugin add code-style@code-style
```

Update later with `codex plugin marketplace upgrade code-style`.

Codex reads the manifests in `.claude-plugin/`, so it needs none of its own. Not yet tried with the real Codex CLI.

## Layout

```
.claude-plugin/plugin.json
skills/caveman-style/SKILL.md
skills/code-cutting/SKILL.md
skills/commenting/SKILL.md
skills/react-conventions/SKILL.md
```
