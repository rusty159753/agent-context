---
type: log
title: Cross-Project Lessons Learned and After Action Report Archive
version: 1.0.0
status: active
tags:
  - lessons-learned
  - aar
  - log
updated: 2026-12-09
---

# Lessons Learned and After Action Report (AAR) Archive

> Guide: On first customization, copy or rename this template to `LESSONSLEARNED-<your-name>.md` (replacing `{user}` with your name) and update the link in `AGENTS.md`. Keep the original template clean if republishing.

Append-only ledger for capturing process, architecture, tooling, and verification insights across projects and milestones, so improvements carry forward and closeout After Action Reports (AARs) rely on evidence rather than memory.

## 1. Operating Protocol (When and How to Update)

1. **Append-only discipline:** Add new rows at the bottom of Section 3 (`LL-001`, `LL-002`, ...). Never delete or rewrite earlier rows; update only `Status` (`Open`, `Adopted`, or `Superseded`) as changes take effect.
2. **Capture triggers:**
   - **Major milestone or hold gate:** Record workflow wins and bottlenecks at each major stage.
   - **Significant friction or failure event:** Record verifier rejections, repeated tool errors, model quota fallbacks, or scope drift.
   - **Project closeout:** Summarize captured lessons into Section 4 (After Action Report) before archiving or releasing.
3. **Evidence standard:** Every lesson must cite concrete file paths, metrics, or log entries.

## 2. Entry Format

| Field | Guidance |
|---|---|
| `ID` | Sequential identifier (`LL-001`, `LL-002`, ...) |
| `Date` | ISO-8601 date (`YYYY-MM-DD`) |
| `Project / Milestone` | Project or gate where the insight occurred |
| `Category` | `Architecture`, `Verification`, `Hygiene/Tooling`, `Orchestration/Quota`, or `Onboarding/UX` |
| `Lesson / Insight` | What happened and why it mattered |
| `Evidence` | Exact file path, metric, or log reference |
| `Workflow Change` | Concrete rule, check, or template change for future work |
| `Status` | `Open`, `Adopted`, or `Superseded` |

## 3. Lessons Learned Ledger

| ID | Date | Project / Milestone | Category | Lesson / Insight | Evidence | Workflow Change | Status |
|---|---|---|---|---|---|---|---|
| `LL-001` | {{YYYY-MM-DD}} | {{Project or Milestone}} | {{Category}} | {{What happened and why it mattered}} | {{Relative file path or log ref}} | {{Concrete rule or template update}} | Open |

## 4. After Action Report (AAR) Archive Template

Copy this block for each completed major project or annual review, or link to the project's own `LESSONSLEARNED.md` AAR.

### AAR: {{Project or Initiative Name}}

- **Closeout date:** {{YYYY-MM-DD}}
- **Overall outcome:** {{One-sentence factual summary}}
- **Planned vs. actual:** {{Scope, schedule, or quality variances with root cause}}
- **Sustain (worked well):** {{Confirmed practices to keep, referencing `LL-NNN` IDs}}
- **Improve (friction or failures):** {{Defects, tool blocks, or bottlenecks observed}}
- **Permanent changes applied:** {{Exact template, rule, or script updates merged}}
- **Open follow-ups:** {{Next actions or deferred items}}
