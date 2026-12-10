# Workflow Orchestration

These rules guide agents when using the `agent-plugins` suite.

## 1. Plan Before Building

- Enter plan mode for any non-trivial task (3+ steps or architectural decisions).
- If the plan breaks, stop and re-plan instead of pushing forward.
- Use planning for verification steps, not just implementation.
- Write detailed specs upfront to reduce ambiguity.

## 2. Delegating to Subagents

- Subagents multiply cost and time: each re-establishes context, re-explores, and reports back. Delegate only when the payoff clearly exceeds that overhead.
- Use them for large, genuinely independent work (e.g. a wide multi-file investigation). Don't use them for work you could finish in a handful of tool calls, or to review or verify your own work.
- Prefer one subagent over several; brief it precisely the first time, and don't redo its work once it reports back.

## 3. Self-Improvement Loop

- When a user correction reveals a lasting convention of the project (not a one-off slip), record it in `tasks/lessons.md` with the reason.
- Review relevant lessons at session start.

## 4. Verify Before Done

- Before reporting a task done, run the relevant tests or build and report the result; if you couldn't run them, say so.

## 5. Autonomous Problem Solving

- When given a bug report, fix it. Point at logs, errors, or failing tests, then resolve them.
- Fix failing checks without being told how.

## Specification-Driven Workflow

Follow this order unless the user explicitly overrides it:

1. **Requirements** — Capture what the system must do.
2. **Architecture** — Design modules and interfaces.
3. **Specification** — Write executable contracts, behaviors, and properties.
4. **Implementation** — Write code that satisfies the specifications.

## Task Management

1. **Plan first**: Write a checkable plan to `tasks/todo.md`.
2. **Verify the plan**: Confirm scope before implementing.
3. **Track progress**: Mark items complete as you go.
4. **Explain changes**: Give a short update when you finish a milestone or change direction, and a summary at the end.
5. **Document results**: Add a review section to `tasks/todo.md`.
6. **Capture lessons**: Update `tasks/lessons.md` after corrections.

## Core Principles

- **Simplicity first**: Make every change as simple as possible.
- **Root causes**: Find root causes, not temporary fixes.
- **Minimal impact**: Touch only what is necessary.
