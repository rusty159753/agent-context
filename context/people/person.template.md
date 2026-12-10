---
type: reference
title: Person Profile Template
version: 1.0.0
status: active
tags:
  - people
  - template
  - profile
updated: 2026-12-09
---

# Person Profile Template

Use this template for a recurring person who participates across two or more projects. Copy **only** the blank code block below into `people/<person-id>.md` inside your customized repository. Do not copy this template file itself into a solo or empty `people/` folder.

Read [./README.md](./README.md) for privacy rules before adding any field, and see [./EXAMPLES.md](./EXAMPLES.md) for fictional examples.

## Blank Copy-Paste Template

```markdown
---
type: reference
title: "<Full Name>"
version: 1.0.0
status: active # active | archived
tags:
  - people
  - <relationship-type>
updated: YYYY-MM-DD
---

# <Full Name>

- **person_id:** `<first-last>`
- **Role and Organization:** <Role, Team or Organization>
- **Relationship Type:** <collaborator | stakeholder | client | vendor | advisor | personal-contact>
- **Decision Authority:** <final-approver | technical-reviewer | budget-owner | consulted | informed-only>
- **Contact Preferences:** <Preferred channel, time zone, cadence>
- **Work Contact (Work-Safe Only):** <Work email or handle; never personal phone or home address>
- **Privacy Level:** work-safe-git
- **Active Since:** YYYY-MM-DD
- **Archived Date:** null

## Active Projects

- `<project-id>` (`PEOPLE.md`): <Role on this project>

## Working Notes (Work-Safe Only)

- <Communication style, review preferences, or domain focus safe for Git history.>
- Keep sensitive personal notes out of Git (use a git-ignored `*.local.md` file if needed).
```
