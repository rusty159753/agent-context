---
type: reference
title: GOST-ARC v6.0.0 Module - Verification Plans, Templates, and Build Closeout
version: 6.0.0
status: active
tags:
  - gost-arc
  - verification-plan
  - templates
  - closeout
  - json
updated: 2026-12-18
---

# GOST-ARC v6.0.0 Module: Verification Plans, Templates, and Build Closeout

Load this module when drafting `GOST_PLAN.md`, writing the mandatory Verification Plan, dispatching Execution Envelopes, tracking initiation steps, or running Build Closeout. Return to [../GOST-ARC-v6.0.0.md](../GOST-ARC-v6.0.0.md) for core governance rules.

## 1. `GOST_PLAN.md` vs. `STATE.md`

| Dimension | `GOST_PLAN.md` | `STATE.md` |
| :--- | :--- | :--- |
| **Purpose** | The plan: immutable Goal, Objectives, Strategies, Tactics, Traceability Table, Scope, and Verification Plan. | The live status: 7-field snapshot for instant session resume. |
| **Change Frequency** | Changes only on approved plan updates or milestone verification. | Overwritten at the end of every file-changing session. |
| **Length Target** | Scales to project scope; keep tables concise. | Always one screen (60 to 120 lines max). |
| **Read Order** | Read when planning, assigning tasks, verifying milestones, or reconciling scope. | Read first on every session resume (after `AGENTS.md`). |

## 2. `GOST_PLAN.md` Traceability and Verification Plan Template

Place both tables in `GOST_PLAN.md` BEFORE assigning any task.

### 2.1 Traceability Table (Zero Orphans Allowed)

```markdown
| ID | Parent ID | Level | Statement | Status |
| :--- | :--- | :--- | :--- | :--- |
| G-1 | None | Goal | <One-sentence outcome approved by Human Authorizer> | Active |
| O-1 | G-1 | Objective | [ ] <Checkbox criterion proving G-1 is complete> | Open |
| S-1 | O-1 | Strategy | <Method or build path to complete O-1> | Open |
| T-1 | S-1 | Tactic | <Measurable, deterministic step executing S-1> | Open |
```

Check at start and at every milestone: every `O-N` links to `G-1`, every `S-N` links to an `O-N`, every `T-N` links to an `S-N`, and every parent has at least one child.

### 2.2 Verification Plan Template (Required Before Any Task Assignment)

```markdown
| Target ID | Proof Needed (Evidence) | How to Check | Checker | Pass or Fail Rule |
| :--- | :--- | :--- | :--- | :--- |
| O-1 | <Concrete artifact, output, or sign-off> | <Exact command, diff, or inspection step> | <Independent agent or Human Authorizer> | PASS if <condition>; FAIL if <condition> |
| T-1 | <Concrete artifact, output, or sign-off> | <Exact command, diff, or inspection step> | <Independent agent or Human Authorizer> | PASS if <condition>; FAIL if <condition> |
```

### 2.3 Worked Verification Plan Examples (Three Non-Software Project Types)

**Example 1: Research and Analysis (Vendor Comparison Report)**

| Target ID | Proof Needed (Evidence) | How to Check | Checker | Pass or Fail Rule |
| :--- | :--- | :--- | :--- | :--- |
| O-1 | Verified comparison matrix in `project/vendor-report.md` with primary-source URLs and access dates | Independent auditor opens every cited URL and verifies pricing and limits against primary vendor pages | Independent Verification Agent | PASS if 100% of claims cite a verified primary source dated within 30 days and unverified claims are marked `NOT VERIFIED`; FAIL if any unsourced claim appears |
| T-1 | Source extraction sheet in `_build/vendor-sources.md` | Check that all 5 candidate vendors have official docs URL, date read, and verbatim pricing tiers | Independent Verification Agent | PASS if 5 of 5 vendors are populated with verbatim figures; FAIL if any vendor is missing or estimated without a label |

**Example 2: Operations and Business Systems (Client Onboarding Standard Operating Procedure)**

| Target ID | Proof Needed (Evidence) | How to Check | Checker | Pass or Fail Rule |
| :--- | :--- | :--- | :--- | :--- |
| O-1 | Completed dry-run log in `_build/dry-run-log.md` and approved procedure in `project/onboarding-sop.md` | Operator walks through the procedure start to finish using two realistic sample clients (normal and missing-document edge case) | Human Authorizer (or Operations Lead) | PASS if operator completes both sample runs without unwritten steps and signs off; FAIL if any step requires tribal knowledge or breaks on missing input |
| T-1 | Exception-handling table in `project/onboarding-sop.md` | Inspect procedure against the 4 known failure cases logged in `GOST_PLAN.md` | Independent Verification Agent | PASS if all 4 failure cases have an explicit owner and fallback step; FAIL if any case lacks an owner or action |

**Example 3: Physical or Product Design (Custom Enclosure Prototype)**

| Target ID | Proof Needed (Evidence) | How to Check | Checker | Pass or Fail Rule |
| :--- | :--- | :--- | :--- | :--- |
| O-1 | Dimensional measurement sheet and fit-test photos in `_build/fit-test-log.md` | Measure printed prototype with calipers against the tolerance table (`+/- 0.3 mm`) and test board assembly fit | Human Authorizer | PASS if all 6 critical dimensions fall within tolerance and board mounts with zero interference; FAIL if any dimension exceeds tolerance |
| T-1 | Bill of Materials (BOM) and clearance check in `_build/bom-check.md` | Cross-check fastener lengths, wall thickness (`>= 2.0 mm`), and thermal vent area against design constraints | Independent Verification Agent | PASS if zero constraint violations appear; FAIL if any wall is under `2.0 mm` or part is unpriced |

*(For Software Build examples, see [./software-appendix.md](./software-appendix.md).)*

## 3. Lean Execution Envelope (Task Brief Template)

When assigning any tactic to a worker agent, strip unrelated history and pass this envelope with its Verification Plan check included:

```xml
<task_description>
[Tactic ID, Parent Strategy ID, atomic instruction, and exact authorized file paths]
</task_description>
<verification_check>
[Copy exact Proof Needed, How to Check, Checker, and Pass/Fail Rule from GOST_PLAN.md]
</verification_check>
<veto_conditions>
- Modify only authorized paths inside _build/ or assigned project/ targets.
- Never claim done without fresh evidence produced in the same turn.
- Do not install dependencies or delete files without Human Authorizer approval.
</veto_conditions>
```

## 4. Build Closeout Checklist (Run in Exact Order)

1. **Verify Objectives:** Confirm every Objective (`O-N`) in `GOST_PLAN.md` is checked `[x]` with passing Verification Plan evidence logged in `WORKHISTORYLOG.md`.
2. **Lessons Learned and After Action Review (AAR):** Review all `LL-NNN` rows in `LESSONSLEARNED.md` and complete the Closeout AAR. Promote reusable rules only after owner approval and privacy sanitization.
3. **Clean and Organize:** Move final verified outputs (including final ICM stage output) into `project/`. Remove or archive temporary scratch files only after asking the Human Authorizer for permission before deleting anything.
4. **Storage Advice:** Advise the owner how to store `_build/` working files versus `project/` deliverables (archive, keep in private repo, or publish `project/` separately).
5. **Public Repository Hygiene:** If publishing to a public repository, create or update `.gitignore` to exclude secrets, `*.local.md`, private notes, `repos/`, and working files the owner does not want shared. Warn the owner explicitly that Git history is permanent.
6. **Private or Local Repository Hygiene:** Even for private or local repositories, advise the owner on folder organization, cleanup, and backup (outside cloud-sync `.git` lock zones such as OneDrive `Documents` or `Desktop`).
7. **Final Status and Git Gate:** Set `STATE.md` status to `done`, update `WORKHISTORYLOG.md` and `DECISIONSLOG.md`, preview `git status` and `git diff` if Git-tracked, and ask explicit Human Authorizer permission before any `git commit` or `git push`.

## 5. Project Initiation Checklist (Machine-Readable JSON, v6.0.0)

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "GOST-ARC Project Initiation Checklist",
  "version": "6.0.0",
  "okf_compliant": true,
  "steps": [
    {
      "step_id": 1,
      "task": "Classify project category with Human Authorizer",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 2,
      "task": "Run Discovery Interview (grill-me, grill-with-docs, or plain fallback) before drafting Goal G-1",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 3,
      "task": "Select Build Model (Native or ICM) and Agent Pattern (start simple); obtain approval and log in DECISIONSLOG.md",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 4,
      "task": "Complete category pre-staging (if Software Build, load gost-arc/software-appendix.md)",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 5,
      "task": "Draft GOST_PLAN.md with Goal G-1, Traceability Table (zero orphans), and mandatory Verification Plan BEFORE assigning any task; obtain Human Authorizer sign-off",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 6,
      "task": "Initialize root continuity files (AGENTS.md with File Map, one-line CLAUDE.md containing @AGENTS.md, GOST_PLAN.md, STATE.md, DECISIONSLOG.md, WORKHISTORYLOG.md, LESSONSLEARNED.md) plus _build/ and project/ folders",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 7,
      "task": "Execute Tactics (or ICM stages) with Verification Plan checks attached, enforcing Reversibility Gate and circuit breakers",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 8,
      "task": "Route verification to independent model family or Human Authorizer for binary PASS/FAIL evidence",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 9,
      "task": "Run 7-step Build Closeout (Objectives, AAR, cleanup, storage/gitignore advice, STATE.md done, ask before commit or push)",
      "completed": false,
      "evidence": null
    }
  ]
}
```
