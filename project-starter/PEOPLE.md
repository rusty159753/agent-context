---
type: reference
title: Project People Roster for {{Project Name}}
version: 1.0.0
status: active
tags:
  - people
  - stakeholders
  - template
updated: "{{YYYY-MM-DD}}"
---

# People Roster for {{Project Name}}

> Guide: **Optional file.** Delete this file or leave it unused for solo projects (People Category 1). Activate it only when a second person joins the project. Follow the rules in `context/people/README.md` (and `context/people/stakeholders.template.md`) in the `agent-context` starter repository. Delete `> Guide:` lines when customized.

- **Project ID:** `{{project-id}}`
- **People Category:** {{Category 2: Personal Multi-Person | Category 3: Professional or Internal | Category 4: Client or External}}
- **Privacy Rule:** Commit work-safe metadata only (`work-safe-git`). Never include personal phone numbers, home addresses, financial IDs, or credentials.

## Roster

Store project roles here. Store cross-project facts for recurring people in `people/<person-id>.md` in your customized context repository, linked by `person_id` only.

| Name | person_id | Project Role | Decision Authority | Preferred Channel | Joined | Status |
|---|---|---|---|---|---|---|
| {{Name}} | `{{first-last}}` or `Inline` | {{Role}} | {{final-approver / technical-reviewer / budget-owner / consulted / informed-only}} | {{Channel, time zone}} | {{YYYY-MM-DD}} | active |

## RACI Matrix (Categories 3 and 4 Only)

> Guide: Remove this section for Category 2 personal projects. Legend: Responsible (R), Accountable (A, exactly one owner per row), Consulted (C), Informed (I).

| Deliverable or Area | Owner (`{{owner-id}}`) | `{{person-id-1}}` | `{{person-id-2}}` |
|---|---|---|---|
| {{Deliverable or scope area}} | A | R | C |
