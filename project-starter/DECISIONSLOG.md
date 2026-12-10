---
type: log
title: Decisions Log for {{Project Name}}
version: 1.0.0
status: active
tags:
  - decisions
  - log
updated: "{{YYYY-MM-DD}}"
---

# Decisions Log for {{Project Name}}

> Guide: Add one row for each real decision. Small, easily reversible choices do not need a row.

## Rules

1. Add new rows at the bottom. Never edit or delete earlier rows.
2. To replace a decision, add a new row noting `"Supersedes D-NNN"` in the decision or reason.
3. Number rows `D-001`, `D-002`, and so on. Never reuse a number.
4. Record the person who made the call under `Decided by`. An agent writes `agent (approved by {{Name}} on YYYY-MM-DD)` only after explicit owner approval.
5. For costly or hard-to-reverse choices, create `decisions/D-NNN-short-title.md` with full context, options, and consequences, and link it from the row.

| ID | Date | Decision | Options considered | Reason | Decided by |
|---|---|---|---|---|---|
| D-001 | {{YYYY-MM-DD}} | {{What was decided}} | {{Option A; Option B}} | {{Why this option won}} | {{Name}} |
