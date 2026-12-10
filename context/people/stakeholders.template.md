---
type: reference
title: Project Stakeholders and RACI Template
version: 1.0.0
status: active
tags:
  - people
  - stakeholders
  - raci
  - template
updated: 2026-12-09
---

# Project Stakeholders and RACI Template

Copy **only** the blank code block below into a project as `PEOPLE.md` (or `people/stakeholders.md` for larger multi-team projects) when a second person joins. It provides a Stakeholder Register and a Responsible, Accountable, Consulted, Informed (RACI) matrix.

> **Category 1 (Solo Build or Experiment) Skip Rule:** If you work alone on a project, skip this template completely. You hold both Responsible and Accountable authority.

Read [./README.md](./README.md) for privacy and category rules, and see [./EXAMPLES.md](./EXAMPLES.md) for fictional examples.

## Blank Copy-Paste Template

```markdown
---
type: reference
title: "<Project Name> Stakeholders"
version: 1.0.0
status: active
tags:
  - stakeholders
  - people
updated: YYYY-MM-DD
---

# Stakeholders: <Project Name>

- **Project ID:** `<project-id>`
- **People Category:** <Category 2: Personal Multi-Person | Category 3: Professional or Internal | Category 4: Client or External>
- **Privacy Rule:** Commit work-safe metadata only (`work-safe-git`). Never include personal phone numbers, home addresses, financial IDs, or credentials.

## Stakeholder Register

| Name | person_id / Profile Ref | Relationship Type | Role / Org | Decision Authority | Contact Preferences | Privacy Level | Active Since | Status |
|---|---|---|---|---|---|---|---|---|
| <Name> | `<first-last>` (shared `people/<first-last>.md` or `Inline`) | <type> | <role> | <authority> | <channel, time zone> | work-safe-git | YYYY-MM-DD | active |

## RACI Matrix (Categories 3 and 4 Only)

Legend: Responsible (R), Accountable (A, exactly one owner per row), Consulted (C), and Informed (I).

| Deliverable or Area | <Person A> | <Person B> | <Person C> |
|---|---|---|---|
| Scope and budget changes | I | A | C |
| Technical implementation | R | I | C |
| Final release approval | C | A | I |

## Communication Rules

- <Where status updates go, who approves scope changes, and what stays outside client-shared repositories.>
```
