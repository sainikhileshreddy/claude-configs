# How to create Skills, Plugins, Agents, and Hooks

Short, practical outline. Follow the steps in order.

## 1. Skills

A skill is a folder with a `SKILL.md` file. Claude loads it on demand or when you type `/skill-name`.

### Where to put it

| Scope   | Path                                      | Who sees it      |
|---------|-------------------------------------------|------------------|
| Personal| `~/.claude/skills/<name>/SKILL.md`        | You, all projects|
| Project | `.claude/skills/<name>/SKILL.md`          | This repo only   |
| Plugin  | `<plugin>/skills/<name>/SKILL.md`         | Wherever installed|

### Minimal SKILL.md

```markdown
---
name: my-skill
description: One sentence that tells Claude when to use this skill.
disable-model-invocation: false   # true = only when user types /my-skill
---

# Title

Instructions Claude must follow when the skill is active.
```

### Steps to create

1. Create the folder: `mkdir -p .claude/skills/my-skill`
2. Write `SKILL.md` with frontmatter + body.
3. Restart the session or type `/my-skill` to test.
4. Keep the body under ~200–300 lines. Put long reference material in side files and link them.

### When to use a skill

- Repeated multi-step procedures.
- Style or documentation rules that would bloat CLAUDE.md.
- Knowledge that is only needed sometimes.

Three starter skills are already in this package:
- `human-readable-code` — your code preferences
- `ste-docs` — STE + ISO + cognitive docs
- `adhd-core` — full ADHD output mode (invoke with `/adhd-core`)

Copy any of them into `~/.claude/skills/` or `.claude/skills/`.

---

## 2. Plugins

A plugin packages skills, agents, hooks, and MCP servers so you can share or reinstall them.

### Structure

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json          # optional manifest
├── skills/
│   └── my-skill/
│       └── SKILL.md
├── agents/                  # optional
│   └── specialist.md
├── hooks/                   # optional
│   └── hooks.json
└── .mcp.json                # optional
```

### Quick start

```bash
# scaffold (if available in your Claude Code version)
claude plugin init my-tool

# or create the folders by hand, then
claude plugin marketplace add /path/to/my-plugin
claude plugin install my-tool@local
```

Skills inside a plugin become namespaced: `/my-plugin:my-skill`.

### When to use a plugin

- You want the same set of skills across many repos.
- You want to version and share the setup with teammates.
- You need to ship hooks or agents together with skills.

For personal use, plain skills in `~/.claude/skills/` are usually enough.

---

## 3. Agents (subagents)

An agent is a specialised Claude that runs in its own context window and returns a summary.

### Where to put it

- Project: `.claude/agents/name.md`
- Personal: `~/.claude/agents/name.md`

### Minimal agent file

```markdown
---
name: data-explorer
description: Explore datasets and report summary statistics. Use for EDA tasks.
tools: ["Read", "Bash", "Grep"]
model: sonnet
maxTurns: 15
---

You are a careful data explorer.
- Read only the files the user points to.
- Prefer simple pandas or polars summaries.
- Return a short structured report, not a long conversation.
```

### When to use an agent

- Side tasks that would flood the main conversation (log analysis, long searches, EDA).
- You want a different model, tool set, or permission mode for that task.
- You need isolation so the main context stays clean.

Claude can invoke agents automatically when the description matches the request, or you can call them explicitly.

---

## 4. Hooks

Hooks are shell commands (or HTTP/MCP calls) that run at fixed lifecycle points. They are deterministic; Claude cannot ignore them.

### Where to configure

In any `settings.json` under a `"hooks"` key:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "path/to/script.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "uv run ruff format \"$file\" || true"
          }
        ]
      }
    ]
  }
}
```

Common events: `SessionStart`, `PreToolUse`, `PostToolUse`, `PermissionRequest`, `Notification`, `SessionEnd`.

Exit code 2 from a PreToolUse hook blocks the tool call.

### Useful patterns for this setup

- Block accidental `rm -rf` or force-push (already partly covered by deny rules).
- Auto-format Python after every Edit/Write.
- Re-inject a short reminder after context compaction.
- Notify when Claude is waiting for input.

Keep hooks simple. Complex logic belongs in skills or agents.

---

## Recommended personal setup (copy-paste order)

1. Put `user-CLAUDE.md.template` content into `~/.claude/CLAUDE.md`.
2. Copy the three skill folders into `~/.claude/skills/`.
3. In each project:
   - Copy `CLAUDE.md` and edit the Commands section.
   - Copy `.claude/settings.json`.
   - Optionally copy `CLAUDE.local.md.example` → `CLAUDE.local.md` and add to `.gitignore`.
4. Install the public ADHD skill if you want the original:  
   `claude plugin marketplace add ayghri/i-have-adhd`  
   `claude plugin install i-have-adhd@i-have-adhd`
5. For team use, commit `CLAUDE.md` and `.claude/settings.json`. Keep `*.local.*` and `CLAUDE.local.md` out of git.

That is the complete minimal system: lean always-on rules, on-demand skills, safe permissions, and clear extension points.
