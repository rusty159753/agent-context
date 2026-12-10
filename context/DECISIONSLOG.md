---
type: log
title: Decisions Log for {{Owner}}'s Context Folder
version: 1.0.0
status: active
tags:
  - decisions
  - log
updated: 2026-12-09
---

# Decisions Log

> Guide: Record settled, meaningful choices here. Small, easy-to-undo edits do not need a row.

## Rules

1. **Append-only:** Add new rows at the bottom. Never edit or delete earlier rows.
2. **Superseding:** To reverse or replace an earlier decision, add a new row and write `Supersedes D-NNN.` in the `Decision` or `Reason` column.
3. **Sequential IDs:** Number rows `D-001`, `D-002`, and so on. Never reuse an ID.
4. **Honest attribution:** `Decided by` names the human decision-maker. An agent writes `agent (approved by {{Owner}} on YYYY-MM-DD)` only after explicit approval, and never invents unstated options.
5. **Major decisions:** For high-cost or hard-to-reverse choices, create `decisions/D-NNN-short-title.md` with context, options, and consequences, and link it from the row.

| ID | Date | Decision | Options considered | Reason | Decided by |
|---|---|---|---|---|---|
| D-001 | {{YYYY-MM-DD}} | {{What was decided}} | {{Option A; Option B}} | {{Why this option was chosen}} | {{Owner}} |
