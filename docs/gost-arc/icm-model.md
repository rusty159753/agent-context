---
type: reference
title: GOST-ARC v6.0.0 Module - Interpretable Context Methodology (ICM) Build Model
version: 6.0.0
status: active
tags:
  - gost-arc
  - icm
  - build-model
  - context-architecture
updated: 2026-12-18
---

# GOST-ARC v6.0.0 Module: Interpretable Context Methodology (ICM) Build Model

Load this module when evaluating or executing a project under the Interpretable Context Methodology (ICM) build model. Return to [../GOST-ARC-v6.0.0.md](../GOST-ARC-v6.0.0.md) for core governance rules.

## 1. What ICM Is and When to Offer It

ICM replaces orchestration code with filesystem structure (Jake Van Clief and David McDermott, `arXiv:2603.16021v2`, read `2026-12-18`). Numbered stage folders carry sequence, plain Markdown `CONTEXT.md` files carry stage contracts, and each stage's `output/` becomes the next stage's input.

Offer ICM when a workflow is staged, sequential, repeatable, and review-heavy, where a human inspects and edits each stage output before the next stage runs. Require Human Authorizer approval and record the choice in `DECISIONSLOG.md`.

## 2. Build Model Decision Table (Grounded in `arXiv:2603.16021v2`)

| Criterion | Choose GOST-ARC Native | Choose ICM Build Model | Source Basis |
| :--- | :--- | :--- | :--- |
| **Execution Order** | Concurrent, parallel, or dynamic multi-agent flows | Strictly sequential stages (`01_`, `02_`, `03_`) | Paper Table 1 and Section 5.2 |
| **Error Recovery** | Needs automated retries, fallbacks, or exception handling | Manual re-run of a failed stage is acceptable | Paper Table 1 |
| **Branching Logic** | Programmatic or AI-driven mid-pipeline branching | Human decides between stages by inspecting files | Paper Table 1 and Section 5.2 |
| **Human Review** | Checkpoint reviews at milestones or end of sprint | Human inspects and edits plain files at every stage boundary | Paper Section 5.1 |
| **Concurrency / Scale** | Real-time multi-agent collaboration or multi-user serving | Local-first, single-agent stage execution | Paper Section 5.2 |
| **Context Ceiling** | Multi-agent thread isolation with Execution Envelopes | Tightly scoped stage loads (under ~8,000 tokens per stage) | `icm-architect/references/core.md` |

**Hard Rule:** Do not use ICM for concurrent multi-agent work, real-time agent debate, or high-concurrency serving.

## 3. GOST-ARC to ICM Mapping Table

| GOST-ARC Concept | ICM Equivalent | Notes |
| :--- | :--- | :--- |
| **Goal (`G-1`) and Objectives (`O-N`)** | Root `GOST_PLAN.md` + root `_build/CONTEXT.md` | Human Authorizer approves `G-1` before scaffolding stages. |
| **Strategy (`S-N`)** | ICM Form (Pipeline, Record Library, Knowledge Bundle, Context Map, or System Map) | Pick the smallest form that fits (see `icm-architect/references/forms.md`). |
| **Tactic (`T-N`)** | Numbered stage folder (`_build/stages/01_<stage-name>/`) | One folder, one job. |
| **Execution Envelope** | Stage `CONTEXT.md` (`Inputs`, `Do NOT load`, `Process`, `Outputs`) | Exact backticked paths split into Working (this run) and Reference (every run). |
| **Evaluation Contract / Verification Plan** | Stage `## Check` gate (human review, script, or small model writing `check.md`) | Non-human checks write `check.md` with first line `pass` or `fail: <why>`. |
| **Shared Rules / Voice / Schemas** | `_build/_shared/` (Layer 3 Factory) | Stable across runs; separated from per-run `output/` (Layer 4 Product). |
| **Final Deliverable** | `project/` folder | At Build Closeout, move the verified final stage output into `project/`. |

## 4. Rules That Stay Mandatory Under ICM

Selecting ICM changes how work flows, never how it is governed. These GOST-ARC rules remain active:

1. **Human Authorizer Goal Sign-Off:** Draft and approve `G-1` in `GOST_PLAN.md` before building stages.
2. **GOST Traceability Chain and Verification Plan:** Every Objective and stage (Tactic) keeps a stable ID, parent, and proof rule in `GOST_PLAN.md`.
3. **Reversibility Gate:** Autonomous for cheap reversible actions; ask permission for destructive, external, or irreversible actions.
4. **Circuit Breakers:** Two-turn fresh-start limit per failing stage, stall escalation, and Thinking Toolkit trigger on unclear framing.
5. **Continuity Logs:** Maintain `STATE.md`, `DECISIONSLOG.md`, `WORKHISTORYLOG.md`, and `LESSONSLEARNED.md`.

## 5. Workspace Layout and `STATE.md` Collision Resolution

Follow Jake Van Clief's `icm-architect` design: every working stage MUST have its own `CONTEXT.md`, and `CLAUDE.md` contains only `@AGENTS.md`. Never use a flat `AGENTS.md` and `CLAUDE.md` layout without stage `CONTEXT.md` files.

```text
<project-root>/
├── AGENTS.md                       # Layer 0: Identity, File Map, routing (<60-150 lines)
├── CLAUDE.md                       # One line: @AGENTS.md
├── GOST_PLAN.md                    # Goal, Traceability Table, Verification Plan
├── STATE.md                        # Single 7-field resume file (mirrors disk stage status)
├── DECISIONSLOG.md, WORKHISTORYLOG.md, LESSONSLEARNED.md
├── _build/
│   ├── CONTEXT.md                  # Layer 1: Pipeline map in one screen
│   ├── _shared/                    # Layer 3: Stable factory references (voice, schemas, rules)
│   ├── _tools/                     # Optional scripts (links.py, index.py, quotes.py)
│   └── stages/
│       ├── 01_<stage-name>/        # Layer 2 + Layer 4: CONTEXT.md, references/, output/
│       └── 02_<stage-name>/        # Layer 2 + Layer 4: CONTEXT.md, references/, output/
└── project/                        # Final deliverable moved here at closeout
```

**`STATE.md` Resolution (Never Keep Two Trackers):**
Under ICM, stage completion lives on disk (existence of stage `output/` artifacts plus `check.md` verdict or human sign-off). Do not maintain a second manual stage checklist inside `STATE.md`. Keep `STATE.md` as the single session-resume snapshot, and point its `Current Stage` field directly to the active stage folder on disk (for example: `02_drafting: awaiting human check on _build/stages/02_drafting/output/draft.md`).

## 6. Stage `CONTEXT.md` Contract Template

Copy this contract into every `_build/stages/NN_<stage-name>/CONTEXT.md` (adapted from `icm-architect/assets/templates/stage-CONTEXT.md`):

```markdown
# 01_<stage-name> - <the job in five words>

One job: <single responsibility of this stage>.
Traceability: T-1 (Parent: S-1 -> O-1 -> G-1)

## Inputs
- Working (this run): `../00_intake/output/<file>.md`
- Reference (every run): `../../_shared/<rules>.md`
- Reference (every run): `references/<stage-guide>.md`

Do NOT load: other stages' references, prior runs, or the full `_shared/` folder.

## Process
1. If an input is missing or empty, stop and report which path is missing.
2. Transform the working input using the listed references only.
3. Keep total stage context under ~8,000 tokens.

## Outputs
- `<artifact>.md` -> `output/`

## Check
<Exact Verification Plan check: human review, script command, or small-model audit writing `check.md` with first line `pass` or `fail: <why>`. Edit output in place; the next stage reads whatever is here.>
```

## 7. Sources, Install Reference, and Worked Example

- **Primary Method Paper:** `https://arxiv.org/html/2603.16021v2` (`arXiv:2603.16021v2`, `2026-03-18`, verified `2026-12-18`).
- **Skill Install Source (`icm-architect`):** `https://github.com/RinDig/icm-architect` (commit `8bc2f5610d3843b3ffa31a142effe6b6337fef3c`, verified `2026-12-18`). Keep folder name `icm-architect` and install into `~/.agents/skills/` (Codex / Gemini CLI), `~/.claude/skills/` (Claude Code), or `agent-context-{user}\repos\icm-architect` if no path is given. Gemini CLI also supports `gemini skills install https://github.com/RinDig/icm-architect.git`.
- **Worked Example (`icm-workspace-builder`):** `https://github.com/rusty159753/icm-workspace-builder` (Status: **NOT VERIFIED**; repository required authentication during the `2026-12-18` audit, so verify paths and files before copying).
- **ICM Walk Test:** Before running production work, a fresh agent with zero memory must open `AGENTS.md`, locate the active stage within at most two more reads, confirm exact input paths and `## Check` rules, confirm status from disk alone, and confirm every relative link resolves.
