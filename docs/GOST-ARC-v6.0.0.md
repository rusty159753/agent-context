---
type: specification
title: GOST-ARC Operating Specification and Governance Framework
version: 6.0.0
status: active
tags:
  - gost-arc
  - governance
  - planning
  - verification
  - icm
  - okf
updated: 2026-12-18
---

# GOST-ARC Operating Specification and Governance Framework (v6.0.0)

*A Universal, Model-Agnostic Framework for Human and Artificial Intelligence (AI) Planning, Execution, and Verification*

> **Scope Note:** Goals, Objectives, Strategy, and Tactics plus Acceptance Criteria, Rules and Guidelines, and Constraints and Circuit Breakers (GOST-ARC) is a suggested framework for complex builds. It is not required for simple, one-shot tasks. Use it for research, content, documentation, operations, physical or product design, creative work, business systems, or software builds. Every file must remain readable by a human.

## Delivery Modes

1. **Stand-Alone Package (Delivery Mode 1):** Give an AI agent this file (`GOST-ARC-v6.0.0.md`) together with its sibling `./gost-arc/` module folder. Load modules only when a step requires them.
2. **Starter Repository (Delivery Mode 2):** Give an AI agent the `agent-context` starter repository (`https://github.com/rusty159753/agent-context`), which includes this framework under `docs/` and ready-to-copy templates under `project-starter/`.

## Module Map (Progressive Disclosure)

Read this core file first. Load a module below only when the current step needs it:

| Module | Path | Load When |
| :--- | :--- | :--- |
| **ICM Build Model** | [./gost-arc/icm-model.md](./gost-arc/icm-model.md) | Choosing or running Interpretable Context Methodology (ICM) |
| **Verification, Templates, and Closeout** | [./gost-arc/verification-and-templates.md](./gost-arc/verification-and-templates.md) | Writing the Verification Plan, `GOST_PLAN.md`, Execution Envelopes, JSON checklist, or Closeout |
| **Skills and Agent Patterns** | [./gost-arc/skills-and-patterns.md](./gost-arc/skills-and-patterns.md) | Running Discovery Interview, installing skills, using Thinking Toolkit, or picking an agent pattern |
| **Software Appendix** | [./gost-arc/software-appendix.md](./gost-arc/software-appendix.md) | Project is classified as a Software Build |
| **Migration and Changes** | [./gost-arc/migration-and-changes.md](./gost-arc/migration-and-changes.md) | Upgrading from a prior GOST-ARC release or auditing version history |

---

## How a User Starts

Paste this prompt to start a new build with any AI agent that can read your project folder:

```text
Read GOST-ARC-v6.0.0.md and start a new build for: [describe your project in 1 to 3 sentences].
Classify the project, run the discovery interview before drafting the Goal, recommend a build model and agent pattern, draft the Verification Plan, and ask for my approval before creating files or assigning work.
```

## How an Agent Starts

Follow these eight steps in exact order on every new GOST-ARC build:

1. **Read this core file.** Do not load all `./gost-arc/` modules up front.
2. **Classify the project** with the Human Authorizer (Section 0).
3. **Run the Discovery Interview** before drafting the Goal (Section 1.1 and [./gost-arc/skills-and-patterns.md](./gost-arc/skills-and-patterns.md)).
4. **Select the Build Model** (Native or ICM, Section 1.2) and **Agent Pattern** (start simple, Section 1.3). Log approved choices in `DECISIONSLOG.md`.
5. **Draft `GOST_PLAN.md`** with the Goal, GOST Traceability Chain, and **Verification Plan** BEFORE assigning any task (Section 3). Get Human Authorizer sign-off.
6. **Create the folder layout and continuity files** (`AGENTS.md`, `CLAUDE.md`, `GOST_PLAN.md`, `STATE.md`, `DECISIONSLOG.md`, `WORKHISTORYLOG.md`, `LESSONSLEARNED.md`, `_build/`, and `project/`).
7. **Execute and verify** each tactic against its Verification Plan proof rule, enforcing the Reversibility Gate and circuit breakers (Section 4).
8. **Run Build Closeout** in order (Section 4.5 and [./gost-arc/verification-and-templates.md](./gost-arc/verification-and-templates.md)).

---

## 0. Project Classification and Pre-Staging

Classify the project with the Human Authorizer before decomposing work. All Markdown documents follow the Open Knowledge Format (OKF): plain Markdown with YAML Ain't Markup Language (YAML) frontmatter (`type`, `title`, `version`, `status`, `tags`, `updated`) and relative links.

| Project Category | Required Pre-Staging Before Execution | Tracking Format |
| :--- | :--- | :--- |
| **Research and Analysis** | Confirm Goal (`G-1`), research questions, primary-source rules, and date or scope bounds in `GOST_PLAN.md`. | Traceability table and source verification ledger. |
| **Content and Documentation** | Confirm Goal (`G-1`), audience, voice or style rules, required structure, and length limits in `GOST_PLAN.md`. | Traceability table and section review checklist. |
| **Operations and Business Systems** | Confirm Goal (`G-1`), inputs, handoffs, exception paths, and operator owners in `GOST_PLAN.md`. | Traceability table and dry-run scenario checklist. |
| **Physical or Product Design** | Confirm Goal (`G-1`), functional constraints, materials or tolerance bounds, safety limits, and prototype gates in `GOST_PLAN.md`. | Traceability table and design-gate checklist. |
| **Creative Projects** | Confirm Goal (`G-1`), creative brief, format constraints, reference examples, and revision stages in `GOST_PLAN.md`. | Traceability table and stage review gates. |
| **Software Builds** | Complete software pre-staging (`PRD.md`, Easy Approach to Requirements Syntax (EARS) specs, and `feature_list.json`). Load [./gost-arc/software-appendix.md](./gost-arc/software-appendix.md). | Machine-readable JavaScript Object Notation (JSON) checklist. |

### Post-Delivery Reconciliation

When execution exposes edge cases or needed adjustments in any project type, compare the finished deliverable against the approved `GOST_PLAN.md` (and any stage contract or specification). Request Human Authorizer approval for any scope or requirement change, update the governing plan or specification, and record the change in `DECISIONSLOG.md`.

### People in Projects (Optional and Lazy Activation)

Solo builds start with zero people files. Add a project `PEOPLE.md` roster only when a second person joins the work. For internal or client projects, record Responsible, Accountable, Consulted, and Informed (RACI) roles and commit only work-safe metadata (never commit private phone numbers, addresses, credentials, or sensitive personal notes; keep sensitive notes outside Git or in `.gitignore`-excluded `*.local.md` files).

---

## 1. Discovery Interview, Build Model Selection, and Agent Patterns

### 1.1 Discovery Interview (Before Drafting the Goal)

Run a structured discovery interview before drafting `G-1`:

- Use `grill-me` for plans, workflows, and ideas.
- Use `grill-with-docs` when the project needs a shared `GLOSSARY.md` and recorded Architecture Decision Records (ADRs).
- Both skills set `disable-model-invocation: true`, so the user must type `/grill-me` or `/grill-with-docs` in tools that enforce that flag. If the skill is unavailable, run the plain fallback in [./gost-arc/skills-and-patterns.md](./gost-arc/skills-and-patterns.md): ask one question at a time with a recommended answer worded so "yes" accepts it, look up facts yourself, and continue until all open branches are settled.
- Write interview outcomes into the Goal draft in `GOST_PLAN.md`, `GLOSSARY.md` (if created), and `DECISIONSLOG.md`.

### 1.2 Build Model Selection (Native vs. ICM)

Choose one build model with the Human Authorizer and log the choice in `DECISIONSLOG.md`:

| Build Model | Best Fit | Do Not Use When | Full Specification |
| :--- | :--- | :--- | :--- |
| **GOST-ARC Native** | Concurrent work, multi-agent coordination, programmatic branching, automated retries, or complex software and systems builds. | A simple, sequential, human-edited pipeline needs no multi-agent coordination. | This file + [./gost-arc/skills-and-patterns.md](./gost-arc/skills-and-patterns.md) |
| **Interpretable Context Methodology (ICM)** | Staged, sequential workflows where a human inspects and edits each stage output, and that file becomes the next stage's input. | Work needs concurrent multi-agent execution, built-in mid-pipeline error recovery, or automated branching. | [./gost-arc/icm-model.md](./gost-arc/icm-model.md) |

Under ICM, these GOST-ARC rules still apply without exception: Human Authorizer Goal sign-off, Reversibility Gate, circuit breakers, Verification Plan, and continuity logs (`STATE.md`, `DECISIONSLOG.md`, `WORKHISTORYLOG.md`, and `LESSONSLEARNED.md`).

### 1.3 Agent Pattern Selection (Start Simple)

Start with the simplest pattern that satisfies the Goal. Add multi-agent complexity only when one agent cannot carry the tool load, context boundary, or verification independence. Load [./gost-arc/skills-and-patterns.md](./gost-arc/skills-and-patterns.md) to pick from the 10 model-agnostic patterns (and optional Google Gemini and Antigravity command mappings), explain the reason, get Human Authorizer approval, and log the choice in `DECISIONSLOG.md`.

---

## 2. Roles, Entry Points, Continuity, and Folder Layout

### 2.1 Separation of Powers and Stateless Boundaries

Separate planning, orchestration, execution, and verification so no worker approves its own work. Pass state through plain Markdown and JSON files on disk, never through long chat history:

- **Human Authorizer:** Classifies the project, approves Goal (`G-1`) and plan changes, approves build model and pattern, and authorizes high-blast actions.
- **Planning Persona (Maximum-Reasoning Tier):** Runs discovery, drafts `GOST_PLAN.md`, and maintains traceability.
- **Orchestration Persona (Generalist Tier):** Coordinates Strategy (`S`) and Tactics (`T`), writes Verification Plan checks, and updates `STATE.md`.
- **Execution Worker (Task-Specific Tier):** Produces scoped outputs inside authorized paths only.
- **Verification Auditor (Independent Model Family or Human):** Runs read-only checks against the Verification Plan and returns binary `[PASS]` or `[FAIL]` verdicts.

### 2.2 Repository Entry Points and Tool Loading

`AGENTS.md` is the canonical root entry file (keep it under 150 lines; include a concise **File Map** table and cite exact paths rather than scanning the full tree). Keep a one-line root `CLAUDE.md` containing only `@AGENTS.md` for Claude Code. For Gemini Command-Line Interface (CLI), set `"context": { "fileName": ["AGENTS.md", "GEMINI.md"] }` in `~/.gemini/settings.json` (or use a one-line `GEMINI.md` pointer `@./AGENTS.md`). Google Antigravity, OpenAI Codex CLI, Cursor, and GitHub Copilot read `AGENTS.md` natively.

### 2.3 Continuity Files (`GOST_PLAN.md` vs. `STATE.md`)

Every GOST-ARC project maintains five root continuity files:

| File | Role | Edit Rule |
| :--- | :--- | :--- |
| **`GOST_PLAN.md`** | The plan: Goal, Objectives, Strategies, Tactics, Traceability Table, Scope, and Verification Plan. | Update only on approved plan changes or milestone verification. |
| **`STATE.md`** | The live status: 7-field session resume snapshot (Goal, Current Stage, Last Decision, Next Single Action, Blockers, Files to Read First, Last Updated). | Read first on resume; overwrite before ending any file-changing session (60 to 120 lines max). Under ICM, `Current Stage` mirrors disk stage status (zero duplicate trackers). |
| **`DECISIONSLOG.md`** | Append-only record of confirmed decisions (`ID`, `Date`, `Decision`, `Options considered`, `Reason`, `Decided by`). | Append new rows only; never edit or delete old rows. |
| **`WORKHISTORYLOG.md`** | Append-only audit trail of completed, verified work with exact paths and evidence. | Append new entries only; never rewrite old entries. |
| **`LESSONSLEARNED.md`** | Milestone lessons ledger (`LL-NNN`) and Closeout After Action Review (AAR). Recommended for all builds via `skill-lessons-learned-aar`. | Append rows at every milestone gate and friction event; run AAR at closeout. |

### 2.4 Project Folder Layout (Working Files vs. Deliverables)

Working files and final deliverables never mix:

```text
<project-root>/
├── AGENTS.md, CLAUDE.md
├── GOST_PLAN.md, STATE.md
├── DECISIONSLOG.md, WORKHISTORYLOG.md, LESSONSLEARNED.md
├── _build/                   # Working files, drafts, notes, scratch
│   ├── stages/               # (ICM only) 01_<stage>/ {CONTEXT.md, references/, output/}
│   └── _shared/              # (ICM only) Stable factory rules, voice, schemas
└── project/                  # Final deliverables only (final ICM stage output moves here)
```

---

## 3. GOST Traceability Chain and Verification Plan

### 3.1 Strict Traceability Chain

Decomposition follows one strict parent-child chain:

1. **Goal (`G-1`):** One immutable intent statement approved by the Human Authorizer.
2. **Objectives (`O-1`, `O-2`, ...):** Answer "how do we know the Goal is done?" Work as checkboxes using Specific, Measurable, Achievable, Relevant, and Task- and Token-Bounded (SMART) criteria. Every Objective links to `G-1`.
3. **Strategies (`S-1`, `S-2`, ...):** Answer "how do we complete the Objectives?" State the method or path. Every Strategy links to one or more parent Objectives.
4. **Tactics (`T-1`, `T-2`, ...):** Answer "how do we do each Strategy?" Each Tactic is measurable, deterministic, and linked to a parent Strategy.

**Traceability Rules:** Every item requires a stable flat Identifier (ID) (`G-1`, `O-1`, `S-1`, `T-1`) and an explicit `Parent ID` in the `GOST_PLAN.md` Traceability Table. Zero orphans are allowed. Every parent must have at least one child. Run an orphan and unmet-Objective check at project start and at every milestone gate.

### 3.2 Verification Plan Requirement (Mandatory Core Rule)

The main agent MUST write a **Verification Plan** inside `GOST_PLAN.md` BEFORE assigning any task.

For every Objective (`O-N`) and Tactic (`T-N`), define:
- **Proof Needed:** Concrete evidence (search output, test log, file diff, link check, dry-run output, or human sign-off). A claim of "done" without evidence does not count.
- **How to Check:** Exact command, inspection method, or checklist procedure.
- **Checker:** Who or what checks it (an independent agent or the Human Authorizer; never the worker that produced the artifact).
- **Pass or Fail Rule:** Explicit binary condition for `[PASS]` vs. `[FAIL]`.

Include the relevant Verification Plan check inside every assigned task brief or stage `CONTEXT.md`. See [./gost-arc/verification-and-templates.md](./gost-arc/verification-and-templates.md) for the template and worked examples across three project types.

---

## 4. ARC Runtime Governance and Build Closeout

### 4.1 Reversibility Gate (Action Gate)

Evaluate blast radius before every action:
- **DO (Autonomous):** Cheap, in-scope, and fully reversible actions (drafting in `_build/`, running read-only checks, local tests).
- **ASK FOR PERMISSION:** Expensive, irreversible, or destructive actions (deleting files, installing skills or dependencies, running external scripts, sending messages, publishing, committing, or pushing to Git).

### 4.2 Project-Appropriate Evaluation Matrix

| Project Category | Valid Evaluation Methods |
| :--- | :--- |
| **Research and Analysis** | Primary-source verification, separation of verified facts vs. assumptions, date and version checks, counter-evidence audit. |
| **Content and Documentation** | Style-standard check, verbatim technical identifier check, link resolution check, target-audience clarity review. |
| **Operations and Business Systems** | Dry-run with realistic sample inputs, missing-input and exception tests, live operator walkthrough. |
| **Physical or Product Design** | Constraint and tolerance audit, safety and compliance checklist, prototype test log, independent peer or human sign-off. |
| **Creative Projects** | Brief and constraint compliance check, reference alignment review, human aesthetic sign-off at each stage gate. |
| **Software Builds** | Automated unit, integration, end-to-end, accessibility, and fault tests (see [./gost-arc/software-appendix.md](./gost-arc/software-appendix.md)). |

**Verification Execution Rules:** Produce fresh evidence in the same turn; return concise diffs or failure traces rather than echoing full unchanged files (Anti-File-Echo Rule); route high-stakes checks to an independent model family or human for blind `[PASS]` or `[FAIL]` verdicts; prune stale assumptions in `STATE.md` and `GOST_PLAN.md` at milestones.

### 4.3 Communication, Tooling, and Skill Rules

- **Human-Facing Prose:** Follow Aerospace, Security and Defence Industries Association of Europe Simplified Technical English 100 (ASD-STE100) at an 80% level: active voice, short sentences, Oxford comma, spell out acronyms on first use (exception: AI), zero em dashes, zero emojis, verbatim technical strings.
- **Agent-to-Agent Handoffs (Caveman Compression):** Drop articles and filler in inter-agent briefs (`[thing] [action] [reason]. [next step].`), keeping paths, commands, and verdicts exact. Switch to full prose for security warnings, Reversibility Gate requests, or conditional logic.
- **Command by Negation:** Delegate intent, boundaries, proof rules, and veto conditions without step-by-step micromanagement.
- **CLI-First Tooling:** Prefer native shell and CLI tools; use on-demand `SKILL.md` files for repeatable workflows; add Model Context Protocol (MCP) servers only when justified.
- **Skills and Dependencies:** Ask before installing any skill, read scripts before running them, pin the installed commit or tag in `DECISIONSLOG.md`, and suggest `agent-context-{user}\repos\<skill-name>` if the user gives no path. If the user's environment cannot install dependencies (such as a chat-only web app), instruct the user to move to an Integrated Development Environment (IDE) or CLI rather than offering a paste workaround. See [./gost-arc/skills-and-patterns.md](./gost-arc/skills-and-patterns.md).

### 4.4 Circuit Breakers and Thinking Toolkit Trigger

- **Two-Turn Fresh-Start Purge:** Maximum 2 corrective attempts per worker thread. If a retry fails, terminate the thread, copy the raw error trace, and start a clean thread with the error as a fixed constraint.
- **Stall Counter:** Two consecutive cycles without measurable progress trigger automatic human escalation.
- **Hard Budgets:** Enforce explicit iteration, time, and token ceilings.
- **Thinking Toolkit Trigger:** Available at every stage. Trigger `thinking-toolkit` when the user reports feeling lost, stuck, or overwhelmed, when the problem is too complex to frame, or when a circuit breaker fires due to unclear framing. Record the result in `GOST_PLAN.md` and `DECISIONSLOG.md`.

### 4.5 Build Closeout (7 Steps in Exact Order)

1. Verify every Objective (`O-N`) passes with the evidence defined in the Verification Plan.
2. Review `LESSONSLEARNED.md` and run the Closeout AAR.
3. Clean and organize `_build/` and `project/`. Move final stage output to `project/` (under ICM). Ask permission before deleting any file.
4. Advise the user on storing build files (`_build/` vs. `project/`).
5. If using a public repository, create or update `.gitignore` to exclude secrets, `*.local.md`, private notes, and unshared working files. Warn the user that Git history is permanent.
6. If using a private or local repository, still advise on organization, cleanup, and backup.
7. Mark `STATE.md` status as `done`, append final entries to `WORKHISTORYLOG.md` and `DECISIONSLOG.md`, and ask permission before any `git commit` or `git push`.

See [./gost-arc/verification-and-templates.md](./gost-arc/verification-and-templates.md) for the full Closeout Checklist and templates.
