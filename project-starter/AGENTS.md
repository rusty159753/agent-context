---
type: reference
title: Agent Rules for {{Project Name}}
version: 1.0.0
status: active
tags:
  - agents
  - entry-point
  - project
updated: "{{YYYY-MM-DD}}"
---

# Agent Rules for {{Project Name}}

> Guide: Copy this folder to start a new project. Keep this file under 80 lines.

{{One or two sentences: what this project is and who it serves.}}

## Start Here

1. Read this file.
2. Read [./STATE.md](./STATE.md). When resuming, report where work stopped first.
3. Read only the files your current task needs using the File Map.
4. For owner or org context, read `{{Context repo path or "None"}}`.

## Quick Facts

- **People Category:** {{Category 1-4 from `context/people/README.md` in starter repo}}
- **Owner:** {{Owner name}}
- **Project ID:** {{ID from PROJECTS.md registry, or local slug}}
- **Status:** {{active | paused | done}}

## File Map

| File | Path | Purpose |
|---|---|---|
| Rules (this file) | [./AGENTS.md](./AGENTS.md) | Entry point and guardrails |
| Claude bridge | [./CLAUDE.md](./CLAUDE.md) | Points Claude tools to AGENTS.md (do not edit) |
| Resume snapshot | [./STATE.md](./STATE.md) | Current status, blockers, and next action |
| Decisions log | [./DECISIONSLOG.md](./DECISIONSLOG.md) | Append-only record of real project decisions |
| Work history | [./WORKHISTORYLOG.md](./WORKHISTORYLOG.md) | Append-only record of verified work |
| Lessons and AAR | [./LESSONSLEARNED.md](./LESSONSLEARNED.md) | Milestone lessons ledger and closeout AAR |
| GOST plan (optional) | [./GOST_STATE.md](./GOST_STATE.md) | Optional Goal/Objectives/Scope; delete file and row if unused |
| People roster (optional) | [./PEOPLE.md](./PEOPLE.md) | Optional roster; delete file and row if solo |

## Rules

1. **Facts only:** Treat `{{...}}` as unknown, never as fact. Ignore `> Guide:` lines.
2. **Cite paths:** Give the file path and section when referring to any file.
3. **Verify before done:** Show the command, output, or file check for every claim.
4. **Ask first** before deleting, sending, publishing, buying, pushing, or leaving this folder.
5. **No secrets:** Never store or read passwords, tokens, or private keys.
6. **Decisions:** Add real choices to [./DECISIONSLOG.md](./DECISIONSLOG.md); never edit old rows.
7. **Lessons:** Record milestone gates and friction in [./LESSONSLEARNED.md](./LESSONSLEARNED.md).
8. **GOST-ARC (optional):** If used, follow `docs/GOST-ARC-v5.2.md` in your starter repo.
9. **Session close:** Update [./STATE.md](./STATE.md) and append to [./WORKHISTORYLOG.md](./WORKHISTORYLOG.md).

## Commands (Delete If Unused)

| Task | Command |
|---|---|
| `{{Build or test task}}` | `{{command}}` |
