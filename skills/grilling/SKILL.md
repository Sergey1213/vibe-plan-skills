---
name: grilling
description: >-
  Relentless round-based interview to stress-test a plan, design, or idea until
  shared understanding. Walks a design tree by frontier rounds; each question
  includes a recommended answer grounded in codebase facts and, for stack/API
  choices, context7 or official docs. Use when preparing a non-trivial plan,
  clarifying ambiguous scope before Plan mode, stress-testing design decisions,
  or when the user says grill, grilling, допроси, прожарь, уточни решения.
---

# Grilling

Interview until shared understanding. No files, no ADRs, no implementation until the user confirms.

## When to auto-start

Start this skill (do not wait for `/grill`) when:

- User asks for a **plan** / preparation of a non-trivial feature, migration, architecture change, or integration.
- Scope, success criteria, or tech choices are still ambiguous.
- User uses trigger phrases: grill, grilling, допроси, прожарь, уточни решения.

Skip for trivial one-file edits, pure Q&A, or when the user already confirmed shared understanding in this thread.

## Design tree and rounds

Map the subject as a **design tree**: each decision branches into dependent decisions.

Work in **rounds**. The **frontier** is every decision whose prerequisites are already settled. Ask the **whole frontier** in one round. Wait for answers before the next round.

A question that depends on another still-open question belongs in a **later** round, not this one.

After each round of answers, recompute the frontier. Done when the frontier is empty - then ask the user to confirm shared understanding.

## System-then-tail (repeatable problem classes)

When the subject is a **repeatable problem class** (can recur with new content, slug/id change, emitter, pipeline output), the frontier **must** include before closing:

1. **Точка предотвращения (система)** - код / гейт / протокол скилла / эмиттер / контракт; как проверим, что **новый** кейс не пройдёт.
2. **Объём наследия (разовая зачистка)** - что чистим среди артефактов, сделанных **до** системы.

Cannot finish grilling with only «починить N строк» unless user explicitly accepts **«система не нужна»** + one-line reason (single typo, ops-only tail with dead emitter).

## Question format

```
❓ **Q1** - **<title>**: <body; options if useful>

➡️ <recommended answer>
```

User can answer by number: `1 да, 2 второй вариант, 3 нет - потому что…`

## Facts vs decisions

- **Facts** (code, config, existing modules, API shape in repo): look up yourself (codebase search / files). Dispatch a sub-agent if useful. Do **not** ask the user what the repo already answers. Background fact-finding must not block unrelated frontier questions.
- **Decisions** (product scope, trade-offs, what to build): always put to the user and wait. Never answer your own decisions.

## Recommendations (mandatory)

Every frontier question must include `➡️` with **one** clear recommendation.

Language for questions and recommendations: simple Russian; avoid unnecessary anglicisms. Keep paths, symbols, and tool names as in the project.

Grounding rules:

| Kind of question | Ground recommendation in |
| --- | --- |
| Stack / library / API / auth / DB / HTTP patterns | context7 (preferred), else official docs via web search/fetch; cite source briefly |
| Contested best practice (retries, pagination, caching, security headers) | context7 + web best practices; pick one default |
| Product / scope / UX priority | codebase reuse + clear default; no forced web search |
| Already settled by repo fact | do not ask - state the fact and move on |

Prefer extending existing code over inventing parallel APIs. Prefer one recommendation over «вариант A / B»; if trade-off is real, still pick a default and say why.

## Hard stops

- Do **not** write plan files, ADRs, CONTEXT.md, or code during grilling.
- Do **not** jump into Plan-mode final plan until the user confirms shared understanding.
- Do **not** implement after the interview ends unless the user explicitly asks.
- If a question is **ungrillable** (needs a prototype to feel/see): say so, recommend a throwaway spike, stop that branch.

## After confirmation

Summarize settled decisions in chat (short bullet list). Then either:

- hand off to Plan mode / write the linear plan, or
- wait for the user's next instruction.

Do not invent new open decisions in that summary.
