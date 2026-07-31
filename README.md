# Claude Code setup package

Lean configuration tuned for Python + ML/DL work with UV, human-readable code, plain-language docs, and ADHD-friendly replies. Designed for teams and large codebases while keeping context cost low.

## Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Project rules (68 lines). Copy to repo root or `.claude/CLAUDE.md`. Edit the Commands section. |
| `user-CLAUDE.md.template` | Personal rules. Copy contents to `~/.claude/CLAUDE.md`. |
| `.claude/settings.json` | Permissions: acceptEdits, safe deny list, ask on commit/push. Commit this. |
| `CLAUDE.local.md.example` | Template for gitignored local overrides. |
| `.claude/settings.local.json.example` | Template for machine-specific settings (model, extra dirs). |
| `skills/` | Three ready skills: human-readable-code, ste-docs, adhd-core. |
| `OUTLINE-skills-plugins-agents-hooks.md` | Practical how-to for extending the system. |

## Quick install

```bash
# 1. Personal preferences (once)
mkdir -p ~/.claude
cp user-CLAUDE.md.template ~/.claude/CLAUDE.md   # or merge into existing

# 2. Skills (once)
cp -r skills/* ~/.claude/skills/

# 3. Per project
cp CLAUDE.md /path/to/your/repo/
mkdir -p /path/to/your/repo/.claude
cp .claude/settings.json /path/to/your/repo/.claude/
# edit Commands section in CLAUDE.md

# 4. Optional: local overrides
cp CLAUDE.local.md.example /path/to/your/repo/CLAUDE.local.md
echo "CLAUDE.local.md" >> /path/to/your/repo/.gitignore
echo ".claude/settings.local.json" >> /path/to/your/repo/.gitignore
```

## Optional public ADHD plugin

```bash
claude plugin marketplace add ayghri/i-have-adhd
claude plugin install i-have-adhd@i-have-adhd
```

Core ADHD rules already live in CLAUDE.md and the `adhd-core` skill. The public plugin gives the full original behaviour if you prefer it.

## Design choices

- CLAUDE.md kept under 70 lines so it is always fully read.
- Detailed procedures live in skills (loaded only when needed).
- Git commit and push always require confirmation.
- Common ignored paths and secrets are denied at the permission layer.
- Documentation rules activate mainly through the ste-docs skill.
- Preferred model note (Sonnet, low effort) is in the user template; set it also in settings if desired.
