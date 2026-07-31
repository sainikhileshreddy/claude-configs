---
name: ste-docs
description: Write or rewrite technical documentation using ASD-STE100, ISO 24495-1, and cognitive accessibility rules. Use for READMEs, design notes, user guides, and any longer explanatory text.
disable-model-invocation: false
---

# STE and plain-language documentation

Write so a reader can act on the first reading.

## Governing principles (ISO 24495-1)

- Relevant: only what the reader needs for the task.
- Findable: clear headings, short sections, logical order.
- Understandable: simple words, short sentences, active voice.
- Usable: numbered steps, concrete examples, no reliance on memory.

## Writing rules (ASD-STE100 + cognitive guidance)

1. One idea per sentence. Prefer under 20–25 words.
2. Use the active voice and the imperative for procedures.
3. Prefer common words. Avoid synonyms that change meaning.
4. Limit noun clusters to three words.
5. Number every multi-step procedure. One action per step.
6. Put the most important information first.
7. Do not force the reader to remember earlier text. Restate or link.
8. Keep critical paths short. Remove optional side paths from the main flow.
9. Use literal language. No idioms, no metaphors, no hedging that adds no information.
10. Cap any single list at five items. Split longer lists.

## Structure template

```
# Title (what the reader will achieve)

## Purpose
One or two sentences.

## Prerequisites
- Item

## Steps
1. Action.
2. Action.

## Result
What success looks like.

## Troubleshooting (optional)
- Symptom → Cause → Fix
```

## Output check

Before sending: delete preamble and closing remarks. Confirm a reader who sees only the first heading and the numbered steps knows what to do.
