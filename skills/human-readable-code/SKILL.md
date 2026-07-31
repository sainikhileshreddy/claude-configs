---
name: human-readable-code
description: Enforce simple, maintainable, human-like Python code. Use when writing or refactoring code, especially when the user wants less abstraction or clearer names.
disable-model-invocation: false
---

# Human-readable code

Apply these rules to every code change in this session.

## Rules

1. Prefer concrete, readable names. `user_count` beats `uc` or `_n`.
2. Do not invent private-looking names that start with a single `_` unless the language or library requires it (standard dunders are fine).
3. Delete any variable that exists only to hold a value used once.
4. Prefer early returns over deep nesting.
5. Use Result-style or explicit success/failure for domain logic. Put try/except only at I/O or system boundaries.
6. Keep the critical path short and linear, especially in data-science scripts.
7. Match the style of the surrounding file. Do not introduce a new pattern just because it is fashionable.
8. Comments and docstrings only when the intent is non-obvious or the user asks.
9. No clever one-liners that force the next reader to pause. Clarity wins.

## When finished

- Show the changed code.
- If a command from CLAUDE.md is relevant (type-check, test, run), run it and report the result in one line.
