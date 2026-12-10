---
type: reference
title: Fictional People Examples (Starter Only)
version: 1.0.0
status: active
tags:
  - people
  - examples
  - starter-only
updated: 2026-12-09
---

# Fictional People Examples (Starter Only)

> **Starter-Only Reference:** Every person, company, email, and project on this page is 100% invented and fictional. **Do not copy this file into your customized `agent-context-<name>` repository**, and never treat these examples as real facts.

Follow the rules in [./README.md](./README.md) and copy only the blank schemas from [./person.template.md](./person.template.md) and [./stakeholders.template.md](./stakeholders.template.md) when needed.

## Category 1: Solo Skill Build or Experiment

- **Project:** `fictional-label-script`
- **Action:** Create **zero** people files. Do not create `PEOPLE.md` or any file in `people/`. The sole owner holds both Responsible and Accountable authority.

## Category 2: Personal Multi-Person Project

- **Project:** `fictional-tool-shed-build`
- **Action:** Create project `PEOPLE.md` with a simple roster table only. Skip the RACI matrix and skip shared `people/` profiles.

```markdown
# Stakeholders: Fictional Tool Shed Build

- **Project ID:** `fictional-tool-shed-build`
- **People Category:** Category 2: Personal Multi-Person
- **Privacy Rule:** Work-safe labels only; keep street addresses and personal phone numbers offline.

| Name | person_id | Role | Preferred Channel | Notes |
|---|---|---|---|---|
| Jordan Patel | `jordan-patel` | Co-organizer and build lead | Group chat (evenings) | Coordinates lumber pickup on Saturdays |
| Samira Chen | `Inline` | Supply inventory helper | Email (weekends) | Tracks loaned tools in the shared sheet |
```

## Category 3: Professional or Internal Business Project

- **Project:** `northstar-portal-upgrade`
- **Action:** Create project `PEOPLE.md` with Stakeholder Register and RACI matrix. Create a shared `people/jordan-patel.md` profile only because `jordan-patel` spans two or more projects.

Shared profile (`people/jordan-patel.md`):

```markdown
---
type: reference
title: "Jordan Patel"
version: 1.0.0
status: active
tags:
  - people
  - collaborator
updated: 2026-12-09
---

# Jordan Patel

- **person_id:** `jordan-patel`
- **Role and Organization:** Operations Systems Lead, Northstar Supply Co.
- **Relationship Type:** collaborator
- **Decision Authority:** technical-reviewer
- **Contact Preferences:** Team chat or pull request comments, Mountain Time (MT), async updates preferred
- **Work Contact (Work-Safe Only):** `j.patel@northstar-example.com`
- **Privacy Level:** work-safe-git
- **Active Since:** 2026-09-15
- **Archived Date:** null

## Active Projects

- `northstar-portal-upgrade` (`PEOPLE.md`): Technical Reviewer
- `northstar-catalog-sync` (`PEOPLE.md`): Architecture Reviewer

## Working Notes (Work-Safe Only)

- Prefers short summary tables before reading long scripts.
- Reviews pull requests Tuesday through Thursday mornings.
```

Project RACI snippet (`PEOPLE.md`):

| Deliverable or Area | Marcus Rivera | Jordan Patel | Elena Sato |
|---|---|---|---|
| Workflow requirements and priority | A | C | C |
| Portal build and data migration | I | R | C |
| Acceptance testing sign-off | A | C | R |

## Category 4: Client or External Engagement

- **Project:** `apex-storefront-rollout`
- **Action:** Keep `work-safe-git` metadata in project `PEOPLE.md` inside the client repo. **Never** copy your global `people/` folder into a client-shared repository.

Shared profile in internal context repo (`people/priya-nair.md`):

```markdown
---
type: reference
title: "Priya Nair"
version: 1.0.0
status: active
tags:
  - people
  - client
updated: 2026-12-09
---

# Priya Nair

- **person_id:** `priya-nair`
- **Role and Organization:** Director of Merchandising, Apex Retail Group
- **Relationship Type:** client
- **Decision Authority:** final-approver
- **Contact Preferences:** Email with weekly Friday milestone summary, Pacific Time (PT)
- **Work Contact (Work-Safe Only):** `priya.nair@apexretail-example.com`
- **Privacy Level:** work-safe-git
- **Active Since:** 2026-11-01
- **Archived Date:** null

## Active Projects

- `apex-storefront-rollout` (`PEOPLE.md`): Executive Sponsor and Final Approver

## Working Notes (Work-Safe Only)

- Approves scope changes and launch dates in writing by email.
- Keep contract pricing and personal phone numbers outside Git in offline client records.
```

Project RACI snippet (`PEOPLE.md`):

| Deliverable or Area | Priya Nair | Elena Sato |
|---|---|---|
| Scope changes and launch approval | A | R |
| Technical architecture and deployment | I | A / R |
| Post-launch defect triage | C | R |
