---
type: reference
title: GOST-ARC v6.0.0 Module - Migration Guide and Version History
version: 6.0.0
status: active
tags:
  - gost-arc
  - migration
  - changelog
updated: 2026-12-18
---

# GOST-ARC v6.0.0 Module: Migration Guide and Version History

Load this module when upgrading an existing `GOST-ARC v5.2.0` project to `v6.0.0` or auditing changes from `v5.2.0`. Return to [../GOST-ARC-v6.0.0.md](../GOST-ARC-v6.0.0.md) for core governance rules.

## 1. Migration Note: Upgrading from `v5.2.0` (`GOST_STATE.md`) to `v6.0.0` (`GOST_PLAN.md`)

Follow these steps to upgrade an active `v5.2.0` project without breaking append-only history:

1. **Rename the Plan File:** Rename `GOST_STATE.md` to `GOST_PLAN.md`. Keep `STATE.md` unchanged as the live 7-field resume snapshot.
2. **Add Traceability and Verification Plan:** Add the Traceability Table (`G-1`, `O-N`, `S-N`, `T-N` with `Parent ID`) and the mandatory Verification Plan table to `GOST_PLAN.md`.
3. **Update References:** Update `AGENTS.md` (File Map and rules) and any prompts or checklists to reference `GOST_PLAN.md` and `GOST-ARC v6.0.0`.
4. **Preserve Append-Only Logs:** Do NOT edit historical entries in `DECISIONSLOG.md`, `WORKHISTORYLOG.md`, or `LESSONSLEARNED.md` that mention `GOST_STATE.md`. Instead, append one new row to `DECISIONSLOG.md` recording the rename from `GOST_STATE.md` to `GOST_PLAN.md`.
5. **Separate Working Files:** Create `_build/` and `project/` folders. Move drafts and intermediate artifacts into `_build/` and keep only final deliverables in `project/`.

## 2. Changes from `v5.2.0` to `v6.0.0`

Every core governance rule from `v5.2.0` (Separation of Powers, Stateless Boundaries, Open Knowledge Format (OKF), `AGENTS.md` + `CLAUDE.md` `@AGENTS.md`, Reversibility Gate, ASD-STE100 human prose, Caveman Compression, Command by Negation, CLI-First Tooling, Two-Turn Fresh-Start Circuit Breaker, and GitHub Sync permission gate) is preserved.

| Area | Change in `v6.0.0` | Reason |
| :--- | :--- | :--- |
| **Architecture and Size Strategy** | Split `GOST-ARC` into a lean core file (`GOST-ARC-v6.0.0.md`) plus 5 on-demand modules in `docs/gost-arc/`. | Reduces context load via progressive disclosure while keeping every rule intact when delivered as a folder. |
| **Version Unification** | Standardized every frontmatter, title, JSON, and prose marker to `v6.0.0` / `6.0.0` (`2026-12-18`). | Eliminates `v5.2` vs. `5.2.0` version drift. |
| **Framing and Start Flows** | Framed GOST-ARC as a suggested framework for complex builds; added "How a User Starts" (paste prompt) and "How an Agent Starts" (8-step cold-start flow). | Resolves "optional vs. required" tension and enables zero-question cold starts. |
| **ICM Build Model** | Added Build Model Selection (Native vs. Interpretable Context Methodology (ICM)), decision table from `arXiv:2603.16021v2`, GOST-ARC to ICM mapping, stage `CONTEXT.md` contract, and `STATE.md` disk-status resolution. | Supports sequential, human-reviewed workflows without multi-agent overhead or duplicate trackers. |
| **GOST Traceability Chain** | Enforced strict `G-1 -> O-N -> S-N -> T-N` chain with flat sequential IDs, explicit `Parent ID`, and zero-orphan checks. | Guarantees every tactic traces to an approved Objective and Goal. |
| **File Rename** | Renamed `GOST_STATE.md` to `GOST_PLAN.md`; added `GOST_PLAN.md` vs. `STATE.md` table and migration note. | Separates the stable plan from the live session snapshot. |
| **Software Bias Removal** | Rewrote core rules for all project types; added equal pre-staging and evaluation rows for research, content, operations, physical/product design, and creative work; moved EARS, `PRD.md`, `feature_list.json`, and Ponytail code ladder to `gost-arc/software-appendix.md`. | Makes GOST-ARC genuinely domain-agnostic. |
| **Verification Plan Rule** | Made a written Verification Plan (Proof Needed, How to Check, Checker, Pass/Fail Rule) mandatory BEFORE assigning any task, with 3 non-software worked examples. | Prevents unverified "done" claims across every project type. |
| **Discovery Interview** | Required `grill-me` or `grill-with-docs` (or verified plain fallback) before drafting Goal `G-1`. | Prevents goal drift and captures shared glossaries and decisions up front. |
| **Companion Skills and Patterns** | Added verified catalog and rules for `skill-lessons-learned-aar`, `thinking-toolkit`, `icm-architect`, and `gemini-agent-patterns` (10 model-agnostic patterns + optional Gemini Neon/Antigravity mapping), plus `agent-context-{user}\repos` and chat-only IDE/CLI redirect. | Replaces ad-hoc tooling with verified, pinned skill workflows. |
| **Folder Layout and Closeout** | Standardized Root Continuity + `_build/` + `project/` separation and the ordered 7-step Build Closeout (including `.gitignore` and permanent Git history warning). | Keeps working files out of deliverables and ensures clean handoffs. |
| **Removed Broken Stand-Alone Links** | Removed unlinked references to `./GITHUB-SYNC.md`, `_system/project-index.yaml`, and `skill-ai_skills` from core prose (kept portable equivalents). | Prevents broken relative links in Delivery Mode 1. |
