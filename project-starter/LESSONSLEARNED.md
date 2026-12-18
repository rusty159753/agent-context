---
type: log
title: Lessons Learned and After Action Report for {{Project Name}}
version: 1.0.0
status: active
tags:
  - lessons-learned
  - aar
  - log
updated: "{{YYYY-MM-DD}}"
---

# Lessons Learned and After Action Report: {{Project Name}}

> Guide: Capture lessons across project milestones instead of relying on memory at closeout. Append new rows at the bottom of Section 2.

## 1. Operating Protocol

1. **Append-only discipline:** Add new rows (`LL-001`, `LL-002`, and so on) at the bottom of Section 2. Never delete or rewrite earlier rows; update only `Status` (`Open`, `Adopted`, or `Superseded`).
2. **Capture triggers:**
   - **Every major milestone or hold gate** (plan sign-off, build completion, verification, release).
   - **Every friction or failure event** (verifier `[FAIL]`, rework loop, quota fallback, tool failure, or scope drift).
   - **Project closeout:** Synthesize all ledger rows into the After Action Report (Section 4) before archiving.
3. **Evidence standard:** Cite exact file paths, test outputs, or [./WORKHISTORYLOG.md](./WORKHISTORYLOG.md) entries. Do not record vague opinions.

## 2. Lessons Learned Ledger

| ID | Date | Milestone | Category | Lesson / Insight | Evidence | Workflow Change for Future Builds | Status |
|---|---|---|---|---|---|---|---|
| `LL-001` | {{YYYY-MM-DD}} | {{Milestone}} | {{Architecture / Verification / Tooling / Process}} | {{What happened and why it mattered}} | {{File path, command output, or log entry}} | {{Concrete rule, check, or template change}} | Open |

## 3. Milestone Capture Checklist

| Milestone | Target Gate | Lessons Captured? | Date Recorded | Notes |
|---|---|---|---|---|
| {{Milestone 1}} | {{Gate 1}} | Pending | {{YYYY-MM-DD}} | |
| Project Closeout AAR | Release | Pending | {{YYYY-MM-DD}} | Complete Section 4 before closing project |

## 4. Closeout After Action Report (AAR) Template

> Guide: Complete this section when the project closes, then promote reusable insights to your context repo `LESSONSLEARNED-{user}.md` file if needed.

### 4.1 Executive Summary

- **Project:** `{{Project Name}}`
- **Closeout date:** `{{YYYY-MM-DD}}`
- **Overall outcome:** `{{One-sentence summary of results}}`

### 4.2 Mission vs. Outcome

| Planned Objective | Actual Result | Variance / Root Cause |
|---|---|---|
| {{Objective 1}} | {{Actual result}} | {{Root cause if varied}} |

### 4.3 Sustain (What Worked Well)

- {{Confirmed practices and adopted improvements from Section 2.}}

### 4.4 Improve (What Failed or Created Friction)

- {{Defects, tool blocks, estimation misses, or process friction.}}

### 4.5 Permanent Changes and Open Follow-Ups

- **Permanent changes applied:** {{Template, test, or rule updates merged.}}
- **Open follow-ups:** {{Backlog items carried forward.}}
