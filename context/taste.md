---
type: reference
title: Output Quality Bar Reference (taste.md)
version: 1.0.0
status: draft
tags:
  - taste
  - quality-bar
  - examples
  - template
updated: 2026-12-09
---

# Taste and Quality Bar (`taste.md`)

Use this file to show AI agents what "good" looks like for **non-writing work** (research briefs, spreadsheets, operational workflows, dashboards, and build plans). Writing style rules belong in [./voice.md](./voice.md).

## 1. Universal Quality Principles

- **Decision-ready first:** Lead with the answer, risk, or recommended action, then show supporting numbers and sources.
- **Verified over plausible:** Label estimates, vendor claims, and assumptions clearly instead of blending them with verified facts.
- **Minimal and practical:** Prefer the simplest spreadsheet, workflow, or checklist a person can maintain every week.

## 2. Baseline Examples: Strong vs. Weak Outputs

### Example A: Executive Research Brief

- **Weak:** Three pages of background history, generic pros and cons, no dates, and a conclusion saying "both options have merit depending on your needs."
- **Strong:** A half-page summary with a three-row comparison table (Cost, Setup Time, Risk), verified prices with source dates, one clear recommendation, and the single next step to test it.

### Example B: Operational Workflow or Standard Operating Procedure (SOP)

- **Weak:** A 25-step wall of prose mixing rules, edge cases, and software clicks without naming an owner or failure fallback.
- **Strong:** A numbered checklist (under 10 steps) showing Owner, Trigger, Action, and "If Blocked" fallback, plus one dry-run test using a real sample item.

### Example C: Data Summary or Spreadsheet Structure

- **Weak:** Merged header cells, mixed date formats, hidden formulas, and totals embedded inside raw data rows.
- **Strong:** One flat raw-data table (one row per record, `YYYY-MM-DD` dates, consistent units), a separate summary tab with visible formulas, and explicit checks (row counts and missing-value flags).

### Example D: Technical or Software Build Plan

- **Weak:** Proposing a custom framework, database cluster, and five new packages before testing whether a built-in tool solves the problem.
- **Strong:** Checking existing tools first, defining pass/fail acceptance checks before building, scoping the smallest working slice, and flagging irreversible changes for owner approval.

## 3. Your Saved Reference Examples

Keep Section 2 intact as a baseline. Add your own real examples below during or after setup ("Gold Standard" to repeat, and "Never Again" to avoid).

### Gold Standard Example (Keep Doing This)

- **Task type:** {{For example: Monthly vendor cost comparison}}
- **Why it worked:** {{For example: Fit on one page, flagged hidden fees, showed break-even volume}}
- **Reference link or snippet:** {{Relative file path or brief description}}

### Never Again Example (Avoid This)

- **Task type:** {{For example: New tool rollout plan}}
- **Why it failed:** {{For example: Skipped training time and buried total cost on page 4}}
- **Correction rule:** {{For example: Put transition hours and total cost in the top summary}}
