---
type: specification
title: GOST Plan for {{Project Name}}
version: 1.0.0
status: draft
tags:
  - gost-plan
  - traceability
  - verification-plan
updated: "{{YYYY-MM-DD}}"
---

# GOST Plan for {{Project Name}}

> Guide: **Suggested add-on for complex builds.** Delete this file if this project is a simple task that does not use Goals, Objectives, Strategy, and Tactics plus Acceptance Criteria, Rules and Guidelines, and Constraints and Circuit Breakers (GOST-ARC). See `docs/GOST-ARC-v6.0.0.md` and `docs/gost-arc/` in the `agent-context` starter repository for full rules.

## Project Classification and Build Setup

- **Project Category:** {{Research and Analysis | Content and Documentation | Operations and Business Systems | Physical or Product Design | Creative Projects | Software Builds}}
- **Build Model:** {{GOST-ARC Native | Interpretable Context Methodology (ICM)}}
- **Agent Pattern:** {{Single call | 01 Single agent | 02 Sequential | 03 Parallel | 04 Loop | 05 Review and critique | 06 Iterative refinement | 07 Coordinator | 08 Hierarchical decomposition | 09 Swarm | 10 Human in the loop}}
- **Discovery Interview Completed:** {{Yes (grill-me / grill-with-docs / plain fallback) on YYYY-MM-DD}}
- **Pinned Skills (if any):** {{Skill name, repo URL, commit SHA or tag, or "None"}}

## Goal (`G-1`)

{{One sentence approved by the Human Authorizer. Every Objective, Strategy, and Tactic must trace back to G-1.}}

- **Approved by:** {{Owner name}} on {{YYYY-MM-DD}}

## GOST Traceability Table

> Guide: Every item needs a stable flat Identifier (ID) (`G-1`, `O-1`, `S-1`, `T-1`) and an explicit `Parent ID`. Zero orphans are allowed. Every parent must have at least one child. Check at project start and at every milestone gate.

| ID | Parent ID | Level | Statement | Status |
| :--- | :--- | :--- | :--- | :--- |
| G-1 | None | Goal | {{Immutable approved Goal statement}} | Active |
| O-1 | G-1 | Objective | [ ] {{Specific, measurable checkbox proving G-1 is complete}} | Open |
| S-1 | O-1 | Strategy | {{Method or path to complete O-1}} | Open |
| T-1 | S-1 | Tactic | {{Measurable, deterministic step executing S-1}} | Open |

## Verification Plan (Mandatory Before Assigning Any Task)

> Guide: Complete this table BEFORE assigning any task or stage. Proof is concrete evidence (search output, test output, file diff, link check, dry-run log, or human sign-off). A claim of "done" without proof does not count. Copy the matching row into every task brief or stage `CONTEXT.md`.

| Target ID | Proof Needed (Evidence) | How to Check | Checker | Pass or Fail Rule |
| :--- | :--- | :--- | :--- | :--- |
| O-1 | {{Exact evidence artifact or sign-off}} | {{Exact command, inspection, or walkthrough}} | {{Independent agent or Human Authorizer}} | PASS if {{condition}}; FAIL if {{condition}} |
| T-1 | {{Exact evidence artifact or sign-off}} | {{Exact command, inspection, or walkthrough}} | {{Independent agent or Human Authorizer}} | PASS if {{condition}}; FAIL if {{condition}} |

## Scope

- **In scope (deliverables in `project/`):** {{List of final deliverables}}
- **Out of scope:** {{Explicit exclusions to prevent scope creep}}
- **Working files (`_build/`):** {{Drafts, research notes, scratch, or ICM stages}}
