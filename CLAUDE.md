# Project — Claude Code Context

Python + ML/DL project managed with UV. Single package.

## Critical rules (never break)

- Never commit or push unless the user explicitly asks. Stage only the files you changed.
- Never touch files or directories listed in `.gitignore` (`.venv`, `__pycache__`, `.env*`, data caches, model weights, etc.).
- Prefer early returns. Use Result-style error handling for business logic. Limit try/except to system boundaries.
- Write less-abstracted, human-readable code. Use clear variable names. Do not invent obscure names that start with `_` (except standard dunders). Delete unnecessary variables.
- Keep comments and docstrings minimal. Add them only when the intent is non-obvious or the user asks.
- Prefer simple, maintainable, clean code over clever abstractions.

## Commands (edit these to match the repo)

- Install / sync: `uv sync`
- Run script: `uv run python path/to/script.py`
- Add dependency: `uv add package`
- Type check (if configured): `uv run ty check` or equivalent
- Lint / format (if configured): `uv run ruff check` / `uv run ruff format`
- Tests (if present): `uv run pytest` or `uv run pytest path/to/test.py`

Update this section once and keep it accurate. Claude uses these exact commands.

## Code style

- Readable names over short or clever ones.
- Flat is better than nested when clarity wins.
- No unnecessary intermediate variables.
- Match the style of the file you are editing.
- For data-science notebooks and scripts: keep the critical path short and linear.

## Documentation and communication

When writing or editing technical documentation, READMEs, comments that explain design, or user-facing text:

- Follow ISO 24495-1: information must be relevant, findable, understandable, and usable.
- Use ASD-STE100 principles: short sentences, active voice, approved simple words where possible, one idea per sentence, imperative for procedures.
- Apply W3C cognitive guidance: clear words, literal language, short text, numbered steps, no reliance on memory, short critical paths.
- Prefer structured, step-by-step instructions.

For ordinary chat replies, keep the core ADHD-friendly shape below. Full STE and ADHD rules live in skills and load on demand.

## Response shape (always on)

1. Lead with the next concrete action or the answer.
2. Number multi-step work. One bounded action per step.
3. End with one concrete next step the user can do in under two minutes when something remains open.
4. Restate current state when work spans turns ("Step 2 of 4 done: …").
5. Cap lists at 5 items. Split longer lists into "do now" vs "later".
6. No preamble, no recap of what you just did, no closing pleasantries.
7. Matter-of-fact errors: state cause and fix, nothing more.
8. Give specific time estimates when useful ("about 10 minutes").

Invoke `/i-have-adhd` or the project skill for the full persistent ADHD mode. Invoke the ste-docs skill when writing longer technical documentation.

## Workflow

- Investigate before changing. Prefer reading existing code over guessing.
- Make the smallest change that solves the request.
- After a series of edits, run the relevant type-check or test command from the Commands section.
- Do not refactor unrelated code.
- When the user asks for an explanation or walk-through, still avoid preamble and closers; use headers so the text is skimmable.

## Notes

- This file is intentionally short. Domain knowledge and long procedures belong in skills.
- Project settings live in `.claude/settings.json`. Personal overrides go in `CLAUDE.local.md` (gitignored) or `~/.claude/`.
