---
type: specification
title: People Framework for Projects
version: 1.0.0
status: active
tags:
  - people
  - stakeholders
  - raci
  - privacy
  - yagni
updated: 2026-12-18
---

# People Framework for Projects

This framework tracks the people involved in a project without adding unnecessary overhead to solo work.

> **Lazy Activation Rule:** In your customized `agent-context-<name>` repository, your `people/` folder starts **empty** (or omitted until needed). Do not copy `EXAMPLES.md` or blank templates into your customized copy. Create a file only when a second person joins a project.

## File Map

| File | Purpose | Link |
|---|---|---|
| `README.md` | Conditions, categories, unlisted rule, field rules, and privacy policy | This file |
| `person.template.md` | Blank individual profile schema with `person_id` | [./person.template.md](./person.template.md) |
| `stakeholders.template.md` | Project stakeholder register and RACI matrix template | [./stakeholders.template.md](./stakeholders.template.md) |
| `EXAMPLES.md` | Starter-only fictional examples (do not copy to personal use) | [./EXAMPLES.md](./EXAMPLES.md) |

## 1. Conditions: When to Create, Update, and Archive

Follow these four lifecycle rules:

1. **When records are needed:** Create people records only when a project involves another person who makes decisions, builds deliverables, reviews work, supplies inputs, or receives outcomes.
2. **Solo zero-file start:** Start every solo project with zero people files. One owner handles everything, so tracking people adds zero value.
3. **Lazy first-person addition without restructuring:** When a second person joins a solo project, add `PEOPLE.md` inside that project folder (or copy the register from [./stakeholders.template.md](./stakeholders.template.md)). Keep `AGENTS.md`, `STATE.md`, and `WORKHISTORYLOG.md` structure unchanged; update only the People Category line in `AGENTS.md` and add one row in `DECISIONSLOG.md`. Create a shared profile at `people/<person-id>.md` inside your customized context repository only when that person spans two or more projects.
4. **When to update and archive:** Update a record whenever a role, decision authority, contact preference, or active status changes. When a person leaves or an engagement ends, set `status: archived` and add `archived_date`. Never delete past records silently, because historical rows in `DECISIONSLOG.md` still need attribution.

## 2. People Categories vs. GOST-ARC Categories

Keep project work type and people exposure separate:

- **GOST-ARC Project Category** describes the work type: `Research and Analysis`, `Content and Documentation`, `Operations and Business Systems`, `Physical or Product Design`, `Creative Projects`, or `Software Builds`.
- **People Category** (1 through 4 below) describes collaboration and external exposure.

| People Category | Description | Required People Records | Skip Rule |
|---|---|---|---|
| **1. Solo Skill Build or Experiment** | One owner building a personal tool, script, skill, or test | None | **Skip `PEOPLE.md` and `people/` completely.** The owner holds both Responsible and Accountable roles. |
| **2. Personal Multi-Person Project** | Non-commercial shared effort (family event, hobby build, household task) | Project `PEOPLE.md` (simple roster table only) | Skip RACI matrix and formal role charts. |
| **3. Professional or Internal Business Project** | Company initiative, operations workflow, or internal build | Project `PEOPLE.md` (Roster and RACI) plus optional shared `people/<person-id>.md` | Keep one-off contacts inline in project `PEOPLE.md` instead of creating shared profiles. |
| **4. Client or External Engagement** | Paid client project, vendor rollout, or external partnership | Project `PEOPLE.md` with strict access boundaries | **Never** place your global `people/` folder inside a client-shared repository. Grant external collaborators Read or Triage access when possible. |

### Rule for Unlisted Categories

If a new project does not match Categories 1 through 4 cleanly, classify it by exposure and collaboration:

1. If only one person participates, use **Category 1**.
2. If multiple people participate informally with no business or external client risk, use **Category 2**.
3. If the work belongs to an organization or internal team, use **Category 3**.
4. If any external client, partner, or outside collaborator receives deliverables or repository access, use **Category 4**.

Record the chosen category in the project `AGENTS.md` and `DECISIONSLOG.md`.

## 3. Layout, Cross-Repo Linking, and Roles

- **Shared profiles (`people/<person-id>.md` in customized repo):** Store stable, work-safe facts about recurring people who appear across two or more projects.
- **Per-project roster (`PEOPLE.md` inside each project):** Track project-specific roles, RACI assignments, and decision authority.
- **Move-proof IDs:** Reference recurring people by `person_id` (for example, `jordan-patel`) rather than fragile relative `../../` file paths that break when repositories move.
- **RACI Matrix (Categories 3 and 4 only):**
  - **Responsible (R):** Does the work to complete the deliverable.
  - **Accountable (A):** Holds final approval authority. Assign exactly one `A` per row.
  - **Consulted (C):** Gives input before work finishes (two-way communication).
  - **Informed (I):** Receives updates after decisions or milestones finish (one-way communication).

### Required vs. Optional Fields by Category

| Field | Cat. 1 (Solo) | Cat. 2 (Personal) | Cat. 3 (Internal) | Cat. 4 (Client) |
|---|---|---|---|---|
| Name and Role | Skip | Required | Required | Required |
| Relationship Type | Skip | Optional | Required | Required |
| Organization or Team | Skip | Skip | Required | Required |
| Decision Authority | Skip | Optional | Required | Required |
| Contact Preferences | Skip | Required | Required | Required |
| RACI Matrix | Skip | Skip | Required | Required |
| Privacy Level | Skip | Required | Required | Required |
| Active and Archived Dates | Skip | Optional | Required | Required |

## 4. Field Definitions (YAGNI)

- **Person ID (`person_id`):** Lowercase hyphenated identifier (`<first-last>`). Keeps attribution intact if names or folders change.
- **Relationship Type:** `collaborator`, `stakeholder`, `client`, `vendor`, `advisor`, or `personal-contact`. Sets agent tone and boundary.
- **Decision Authority:** `final-approver`, `technical-reviewer`, `budget-owner`, `consulted`, or `informed-only`. Stops agents from treating casual comments as scope approvals.
- **Contact Preferences:** Preferred channel, time zone, and cadence (for example, `Email, Mountain Time (MT), async`).
- **Privacy Level:** `work-safe-git` (safe for private Git) or `local-only-ignored` (git-ignored local notes or offline tools only).
- **Active and Archived Dates:** `active_since` (`YYYY-MM-DD`) and `archived_date` (`YYYY-MM-DD` or `null`).

## 5. Privacy and `*.local.md` Policy

Do not assume a private GitHub repository makes sensitive personal data safe:

1. **Permanent Git history:** Every commit remains in Git history. Removing leaked data later requires rewriting history and breaks clones across machines.
2. **No automatic secret scanning on personal private repos:** Personal private GitHub repositories lack GitHub Secret Protection unless covered by Team or Enterprise Advanced Security.
3. **Commit work-safe metadata only (`work-safe-git`):** Allowed fields are name, `person_id`, role, organization, work email or handle, relationship type, decision authority, contact preferences, privacy level, and active or archived dates.
4. **Keep sensitive data in `*.local.md` or offline:** Never commit personal phone numbers, home addresses, financial or tax IDs, passwords, API keys, or sensitive Human Resources (HR) notes. Store sensitive relationship notes in git-ignored `people/*.local.md` files (protected by `.gitignore`) or offline tools.
