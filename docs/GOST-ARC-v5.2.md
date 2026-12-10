---
type: specification
title: GOST-ARC Multi-Agent Operating Specification & Governance Framework
version: 5.2.0
status: active
tags:
  - gost-arc
  - governance
  - multi-agent
  - okf
  - specification
updated: 2026-12-09
---

# GOST-ARC Multi-Agent Operating Specification & Governance Framework

*A Universal, Model-Agnostic Directive for Agentic Planning, Execution, and Evaluation (Version 5.2)*

> **Optional Add-On Framework:** GOST-ARC v5.2 is an **optional** governance layer inside `agent-context` designed for multi-agent engineering, research, and complex structured builds. Solo or casual users who only want personal AI context can skip this document and delete the optional `project-starter/GOST_STATE.md` template.

## Executive Summary

The **Goals, Objectives, Strategy, and Tactics (GOST) and Acceptance Criteria, Rules and Guidelines, and Constraints and Circuit Breakers (ARC)** framework is a portable, model-agnostic operating specification for Artificial Intelligence (AI) multi-agent systems. It pairs structured **GOST** planning with the **ARC** runtime governance layer.

GOST-ARC serves as an optional foundational framework across all project categories. It enforces **project classification**, **stateless thread boundaries**, **Open Knowledge Format (OKF) Markdown standardization**, **four-file workspace continuity (`GOST_STATE.md`, `STATE.md`, `DECISIONSLOG.md`, and `WORKHISTORYLOG.md`)** with an optional **`LESSONSLEARNED.md`** milestone companion, **project-appropriate evaluations**, **diff-only verification**, and **blind cross-model auditing**.

## 0. Project Classification & Pre-Staging

Before decomposing work inside GOST-ARC, the Planning Persona must classify the project category with the Human Authorizer. GOST-ARC governs all categories, while category-specific pre-staging runs first when required. All project documentation must conform to the **Open Knowledge Format (OKF)** using plain Markdown files containing standardized YAML Ain't Markup Language (YAML) frontmatter.

| Project Category | Required Pre-Staging Before GOST Execution | Checklist & Tracking Format |
| :--- | :--- | :--- |
| **Software Build** | Establish `PRD.md` (Product Requirements Document) and `specs/<feature>/spec.md` using Easy Approach to Requirements Syntax (EARS: `WHILE <state>, WHEN <trigger>, the <system> SHALL <response>`, plus `IF <fault>, THEN`). | Machine-readable JavaScript Object Notation (JSON) checklist (such as `feature_list.json` initialized with `"passes": false`) to prevent accidental AI edits. |
| **Research, Strategy, Content, or Operations** | Confirm Goal `[G]`, scope boundaries, and source or quality criteria directly in `GOST_STATE.md`. | Explicit milestone table or structured JSON checklist when tracking multi-item deliverables. |
| **Future Categories** | Define custom pre-staging rules here as new project categories are added. | Match checklist rigidity to risk of silent AI drift. |

### Post-Implementation Reconciliation (Software Builds)

When coding exposes edge cases or intentional adjustments, the executing agent must compare the finished code against `specs/<feature>/spec.md`, request Human Authorizer approval for any spec change, and commit the updated specification alongside the code.

### People in Projects (Optional & Lazy Activation)

Refer to the `people/` framework (`context/people/README.md`, `context/people/person.template.md`, and `context/people/stakeholders.template.md`) whenever a project involves collaborators, stakeholders, or clients. People tracking is optional per project and follows lazy activation:

* **Solo Zero-File Start**: Solo skill builds, personal experiments, and single-owner tasks start with zero people files.
* **Lazy Activation**: Create shared `people/` profiles or a per-project `PEOPLE.md` roster only when a second person joins the work, without restructuring existing project files.
* **Professional Roles**: Professional and client projects record roles and responsibilities (such as Responsible, Accountable, Consulted, and Informed, or RACI).
* **Work-Safe Git Privacy**: Commit only work-safe metadata (name, role, work handle, decision authority, and contact preferences). Keep sensitive personal notes outside Git or in `.gitignore`-excluded `*.local.md` files, because Git history is permanent and personal private repositories lack GitHub Secret Protection.

## 1. Separation of Powers & Stateless Model Routing

Execution authority is partitioned across distinct functional personas to eliminate self-approval bias, prevent goal drift, and avoid context degradation in multi-turn runs.

Personas operate within **Stateless Thread Boundaries**, passing state asynchronously through local Markdown and JSON files formatted under OKF standards rather than continuous chat history.

```text
HUMAN AUTHORIZER
  │ (Classifies project, approves Goal [G], modifies Objectives [O], authorizes high-blast actions)
  ▼
PLANNING PERSONA (Assigned: Maximum-Reasoning / Long-Context Tier)
  │ (Drafts G & O, pre-stages PRD/Spec for software, maintains GOST_STATE.md)
  ▼
ORCHESTRATION PERSONA (Assigned: Generalist / High-Context Tier)
  │ (Co-creates Strategy [S], defines Tactics [T] & Evaluation Contracts, updates STATE.md)
  ▼
SPECIALIST SUBAGENTS / WORKERS (Assigned: Task-Specific / Low-Latency Tier)
  ├── Execution Subagent: Stateless code, content, or artifact generation
  └── Verification Subagent: Cross-model blind auditor (Independent model family)
```

### Model Capability Tier Routing Matrix

Tasks route dynamically by required capability rather than fixed vendor names:

* **Maximum-Reasoning / Long-Context Tier**: Deep architectural synthesis, systemic logic, and cross-session alignment. Used by the **Planning Persona**.
* **Generalist / High-Context Tier**: Strong context capacity and structured tool handling. Used by the **Orchestration Persona**.
* **Task-Specific / Low-Latency Tier**: Fast, focused execution models. Used by **Specialist Execution Workers**.
* **Independent Auditor Tier**: A separate model family from the execution worker. Used by the **Verification Subagent** for blind audits.

### Antigravity `/swarm` Coordination Guidance

When executing parallel multi-agent builds in Google Antigravity `/swarm`, follow the `gemini-agent-patterns` skill (`SKILL.md` and `references/antigravity-execution.md`) alongside these rules:

* **No-Code Coordinator**: The coordinator decomposes work, tracks dependencies, integrates outputs, and avoids editing files assigned to workers.
* **Disjoint File Ownership**: Assign strictly non-overlapping file paths in every worker brief. Concurrent authors run in isolated workspaces (`workspace: "share"` or `workspace: "branch"`), while read-only explorers and verifiers keep `workspace: "inherit"`.
* **Public Briefs**: Every `add` brief posts publicly to the shared board. State owned paths, forbidden paths, evaluation contracts, veto conditions, and the `@name` handoff target (use `fork` only when warm conversation history is required).
* **Read-Only Verifier Ratio**: Assign one dedicated read-only verifier per two to four authors. Verifiers never edit deliverables; they run checks, inspect diffs, and return defects to authors.
* **Role-to-Model Routing on Approval**: Workers inherit the coordinator model by default. Inspect available models with `swarm{action: "models"}`, propose a role-to-model roster, and pin per-worker models only upon explicit Human Authorizer approval. Switch waiting workers in place with `swarm{action: "model"}` only for quota or capacity fallback; never kill and re-add a worker to change models.

## 2. Entry Points, Open Knowledge Format (OKF), & Continuity Architecture

### Open Knowledge Format (OKF) Standard

All Markdown files created or managed under GOST-ARC must comply with OKF specifications to ensure full interoperability between human writers, vector tools, visualizers, and AI agents:

1. **Standardized YAML Frontmatter**: Every Markdown file MUST begin with a YAML frontmatter block containing metadata fields appropriate for its type:
   ```yaml
   ---
   type: specification # Types: concept, reference, decision, specification, state, log, checklist
   title: Human-Readable Document Title
   version: 1.0.0
   status: active # Statuses: draft, active, completed, deprecated
   tags:
     - tag-one
     - tag-two
   updated: YYYY-MM-DD
   ---
   ```
2. **Explicit Knowledge Graph Linking**: Use standard relative Markdown links (for example, pointing to `./PRD.md` or sibling specifications when those target files exist in the repository) to connect concepts and specs. This forms a navigable knowledge graph that agents can traverse directly.
3. **Progressive Disclosure**: Use an `index.md` entry point where appropriate to allow agents to discover directory hierarchies top-down without context window saturation.

### Universal Repository Entry Points & Tool-Loading Rules

`AGENTS.md` is the canonical cross-tool repository instruction file, stewarded as an open standard under the Agentic AI Foundation ([https://agents.md/](https://agents.md/), accessed `2026-12-07`). Keep `AGENTS.md` formatted as an OKF file (`type: reference`) strictly under 150 to 200 lines. Treat it as a concise table of contents listing project boundaries, writing rules, key commands, and pointers to owning files. Never duplicate instruction prose across tool-specific files.

| AI Tool / Surface | Native Instruction Loading | Required Bridge or Config | Verified Source (Accessed `2026-12-07`) |
| :--- | :--- | :--- | :--- |
| **OpenAI Codex Command-Line Interface (CLI)** | Reads `AGENTS.override.md`, then `AGENTS.md` natively from repository root to working directory. | None. | [https://developers.openai.com/codex/agent-configuration/agents-md](https://developers.openai.com/codex/agent-configuration/agents-md) |
| **Cursor** | Reads plain-Markdown `AGENTS.md` natively alongside `.cursor/rules/*.mdc`. | None (unless using `.mdc` path globs). | [https://cursor.com/docs/context/rules](https://cursor.com/docs/context/rules) |
| **GitHub Copilot** | Reads `AGENTS.md` natively at repository level. | None. | [https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) |
| **Google Antigravity** | Reads both `GEMINI.md` and `AGENTS.md` natively alongside `.agents/rules/*.md`. | None. | [https://antigravity.google/docs/rules.md](https://antigravity.google/docs/rules.md) |
| **Google Gemini CLI** | Defaults to `GEMINI.md` unless configured otherwise. | Configure `context.fileName` (such as `["AGENTS.md", "GEMINI.md"]`) in `~/.gemini/settings.json` or `.gemini/settings.json`. No `GEMINI.md` bridge file is required when configured. | [https://geminicli.com/docs/cli/gemini-md/](https://geminicli.com/docs/cli/gemini-md/) |
| **Claude Code** | Reads `CLAUDE.md` natively and reads `AGENTS.md` only when no `CLAUDE.md` exists at or above the working directory. | Keep a one-line root `CLAUDE.md` containing only `@AGENTS.md` so parent `CLAUDE.md` files never shadow project rules and Windows symlinks are unnecessary. | [https://code.claude.com/docs/en/memory](https://code.claude.com/docs/en/memory) |
| **Chat-Only Web Apps** | ChatGPT Projects, Claude.ai Projects, and Gemini Web Gems do not auto-load local disk files. | Export or upload curated context files manually into each Project or Gem. | [https://help.openai.com/en/articles/10043543-projects-in-ChatGPT](https://help.openai.com/en/articles/10043543-projects-in-ChatGPT), [https://support.claude.com/en/articles/9427010-what-are-projects](https://support.claude.com/en/articles/9427010-what-are-projects), [https://support.google.com/gemini/answer/15082404](https://support.google.com/gemini/answer/15082404) |

* **On-Demand Skills (`SKILL.md`)**: Move repeatable, specialized procedures out of `AGENTS.md` into modular `SKILL.md` files (`type: reference`) that load only when needed.

### File Map & Minimal File Management

Every repository root `AGENTS.md` must include (or link directly to) a concise **File Map** table listing key files, paths, and purposes. Apply minimal file management on every turn:

* **No Full-Repo Scanning for One File**: Check the File Map or `.okf/index.md` first instead of scanning the entire directory tree to locate a single document.
* **Cite Exact Paths**: Reference exact repo-relative file paths (and line ranges where helpful) in plans, handoffs, and audit reports.
* **Single Project Registry Pattern**: Across multi-project workspaces, maintain one authoritative index following the `_system/project-index.yaml` pattern (recording `id`, `path`, `git_root`, `entry_points`, `key_docs`, `deny_patterns`, and optional cross-machine fields such as `machines` and `paths`) rather than creating competing project lists.

### Four-File Continuity Architecture

Every GOST-ARC project maintains four required root tracking files formatted under OKF standards so any agent can resume cleanly on any workstation:

1. **`GOST_STATE.md` (GOST Reference Anchor)**: `type: specification`. Documents the canonical Goal `[G]`, Objectives `[O]`, Strategy `[S]`, project classification, and settled scope boundaries for reference. Planning threads read and write here.
2. **`STATE.md` (Active Build Snapshot)**: `type: state`. Tracks the live state of the project for instant session resumption.
3. **`DECISIONSLOG.md` (Append-Only Decision Record)**: `type: log`. Records confirmed decisions in an append-only table (`ID`, `Date`, `Decision`, `Options Considered`, `Reason`, and `Decided By`). Never edit or delete earlier entries; add a new superseding entry when a decision changes. For complex architectural trade-offs that require multi-page analysis, add standalone Architecture Decision Records (ADRs) under `docs/adr/` and link them from `DECISIONSLOG.md`.
4. **`WORKHISTORYLOG.md` (Append-Only Audit Trail)**: `type: log`. Records completed milestones, files created or modified, verification evidence, and dates in chronological order. Never rewrite or delete past verified entries.

#### Optional Milestone & Closeout Companion: `LESSONSLEARNED.md`

Projects may add `LESSONSLEARNED.md` (`type: log`) as an **optional companion** alongside the four required continuity files. Use it to capture defects, workflow wins, model fallback events, and process friction at major milestone gates, and complete its After Action Report (AAR) section at project closeout. Keeping `LESSONSLEARNED.md` optional preserves a lean day-one setup for small tasks while giving multi-stage builds a durable feedback loop.

#### Explicit `STATE.md` Resume & Exit Rule

`STATE.md` exists so a returning human can ask an agent where work stopped. Every agent must **read `STATE.md` first on session resume** before running tasks, and **update `STATE.md` before ending any session that changed project files**. Keep `STATE.md` under one page (60 to 120 lines) and never paste raw chat transcripts into it. Include all seven minimum fields:

1. **Goal**: One to two sentences stating the target outcome.
2. **Current Stage**: Active stage, completed items with evidence, and remaining items.
3. **Last Decision**: Latest confirmed choice and rejected options, linked to `DECISIONSLOG.md`.
4. **Next Single Action**: One concrete, immediately runnable task.
5. **Blockers or Pending Approvals**: Active blockers or pending human sign-offs, or `None`.
6. **Files to Read First**: Repo-relative paths to key specs, trackers, and logs.
7. **Last Updated Date**: `YYYY-MM-DD` date (plus active machine name, branch, and status: `active`, `paused`, `blocked`, or `done`).

*Optional Verification Field*: Templates may also include a dedicated **Last Verified** section (recording the latest verification date, command or check, and passing evidence, as used in the starter `STATE.md` templates), or record that evidence inline under **Current Stage**.

### Personal Context Layer (Loaded on Demand)

When working inside a personal agent-context workspace, keep portable user context outside project repositories and load files on demand by progressive disclosure:

* **Level 1 (Core Context)**: `me.md` (stable personal role, priorities, and decision boundaries) and `company.md` (single-organization facts, approved claims, and domain terms; maintain one repository per organization to prevent cross-business fact leaks).
* **Level 2 (Task-Specific Context)**: `voice.md` (writing style loaded only for writing tasks), `taste.md` (non-writing quality examples), `HARDWARE.md` (machines, Operating Systems (OS), and local tools), `SOFTWARE.md` (apps, AI subscriptions, and services), `PROJECTS.md` (pointer to the workspace project registry), `LESSONSLEARNED.md` (system-wide lessons and AAR archive), `agent-scratchpad.md` (optional temporary capture pad), and `people/` (optional collaborator profiles).
* **Secret Hygiene**: Never store passwords, Application Programming Interface (API) keys, tokens, or private personal identifiers in context files.

### Portable Skills Repository & Catalog Standard

Centralize reusable `SKILL.md` packages in one canonical skills repository rather than scattering copies across projects or tool folders:

* **Edit Only in Canonical Repo**: Create and edit skills solely inside the repository `skills/` directory; never edit files directly inside installed tool directories (`~/.claude/skills`, `~/.codex/skills`, `~/.agents/skills`, or `~/.gemini/config/skills`).
* **Catalog Discovery (`.okf/index.md`)**: Check `.okf/index.md` before assuming a skill exists or building a new one. Entries marked `type: external` are cataloged for visibility and are not installed locally.
* **Tooling Scripts & Lift-and-Shift Imports**: Add, link, and sync skills using repository scripts (such as `tooling/add-skill.ps1`, `tooling/add-skill.sh`, `tooling/setup-windows.ps1`, `tooling/setup-mac.sh`, `tooling/sync-skills.ps1`, and `tooling/sync-skills.sh`). Treat third-party imports as lift-and-shift: preserve original content without rewriting unless maintaining an explicit fork.
* **Change Log & Secret Hygiene**: Record notable skill additions, removals, or edits using an International Organization for Standardization 8601 (ISO-8601) dated entry (`YYYY-MM-DD`) in `.okf/log.md`. Store zero secrets or credentials in the repository.
* **Sync Policy & Reinstall Refresh**: Run daily pull-only sync (`git pull --ff-only`) for read-only cross-machine updates, and require explicit Human Authorizer approval before every `git push`. Because some tools (such as Google Antigravity) install copies rather than live symlinks, rerun the setup or reinstall step whenever a skill changes.
* **Worked Example (`skill-ai_skills` pattern)**: A canonical skills repository such as `skill-ai_skills` stores skills under `skills/<category>/<skill-name>/SKILL.md`, tracks installed versus `type: external` entries in `.okf/index.md`, logs dated updates in `.okf/log.md`, syncs across machines through `tooling/` scripts on a daily pull-only schedule, and keeps every `git push` explicit.

### GOST Planning Sequence

Decomposition follows the strict dependency sequence: **Goal -> Objectives -> Strategy -> Tactics (GOST)**.

#### Goal (G): Immutable Drift Anchor

* Read-only intent statement approved explicitly by the Human Authorizer. Every tactical task envelope must trace back to a valid Goal identifier (ID).

#### Objectives (O): Token-Bounded SMART Criteria

When all objectives are complete, they validate that the Goal has been achieved. Objectives follow adapted **Specific, Measurable, Achievable, Relevant, and Task- and Token-Bounded (SMART)** criteria:

* **S (Specific)**: Unambiguous outcome boundaries and explicitly defined target states.
* **M (Measurable by Evidence)**: Validated strictly via deterministic outputs (passing tests, linter logs, verified sources, or clean diffs), never by agent self-reporting.
* **A (Achievable in Context)**: Scaled to subagent context windows, token budgets, and available tool schemas.
* **R (Relevant to Goal)**: Directly traceable to the parent Goal ID to prevent scope creep.
* **T (Task- and Token-Bounded)**: Uses explicit execution bounds (iteration caps, stall counters, and token or cost budgets) instead of vague calendar dates.

#### Strategy (S): Joint Architectural Design

* **Authored Jointly**: Planning Persona + Orchestration Persona.
* **Scope**: Agent topology, task decomposition, evaluation design, resource allocation, and state boundaries. Apply You Aren't Gonna Need It (YAGNI); do not overengineer. The simplest path that satisfies the Goal and passes evaluation is usually the most correct.

#### Tactics / Tasks (T): Lean Execution Envelopes

When dispatching a task to a worker model, the Orchestration Persona strips away unrelated history and passes a clean, focused **Execution Envelope** (following the "Agent-to-Agent Communication (Caveman Compression)" rule in Section 3):

```xml
<task_description>
[Insert atomic task instruction and target file paths here]
</task_description>
<evaluation_contract>
[Insert exact testable pass/fail criteria and required evidence]
</evaluation_contract>
<veto_conditions>
- Do not modify files outside the authorized scope.
- Do not add external dependencies without approval.
</veto_conditions>
```

## 3. ARC Runtime Execution, Evaluation, & Governance Layer

### Standing Rules: Reversibility Gate (Action Gate)

Before invoking any tool or taking an action, the executing agent evaluates the action's blast radius:

* **DO (Autonomous Execution)**: Execute silently and autonomously if the action is cheap, within scope, and fully reversible (for example, writing to scratch files, running local unit tests, or linting).
* **ASK FOR PERMISSION**: Pause execution and request explicit Human Authorizer approval if the action is expensive, irreversible, or destructive (for example, repository pushes, production deployments, system config modification, or deleting files outside scratch).

### Acceptance Criteria & Evaluation Design (A)

Good evaluations turn an unknown product into a tested, trusted product. Every project must define **valid, project-appropriate evaluations** before execution starts; never rely on a single one-size-fits-all test method.

#### 1. Pre-Work Evaluation Contract

Before starting a milestone or task, the Orchestration Persona (and Verification Subagent, for high-risk work) defines written pass/fail criteria covering:

* **Core Functional Proof**: What concrete behavior, output, or calculation proves the work does what the Goal requires?
* **Failure-Mode & Edge-Case Checks**: What breaks this deliverable if inputs are missing, malformed, offline, or out of order?
* **Evidence Artifact**: What exact command output, test log, audit checklist, or diff must be produced in the same turn?

#### 2. Project-Appropriate Evaluation Matrix

Select only the evaluation methods that fit the project category:

| Project Type | Valid Evaluation Methods |
| :--- | :--- |
| **Software (Web / Browser)** | Automated unit and integration tests, live end-to-end user-flow tests (such as Playwright), automated accessibility checks (such as `@axe-core/playwright`), and manual device checks. |
| **Software (Mobile / Native / CLI / Backend)** | Automated unit and integration tests, data-integrity and offline/sync fault tests, Command-Line Interface (CLI) exit/output verification, and live runs on target hardware (such as sideloaded Android builds). |
| **Research & Analysis** | Primary-source verification, explicit separation of verified facts versus assumptions or vendor claims, date and version checks, and counter-evidence review. |
| **Content & Documentation** | Writing-standard compliance check, verbatim technical identifier check, and target-audience clarity check. |
| **Business Workflows & Systems** | Dry-run execution using realistic sample inputs, edge-case failure tests, and live operator walkthroughs. |

#### 3. Verification Execution Rules

* **Verification Before Completion**: Claims of completion require fresh, deterministic evidence produced in the same turn.
* **Anti-File-Echo Rule**: Subagents must not re-output entire unchanged files or raw, unparsed terminal dumps. Return only modified blocks, concise failure traces, or clean diffs.
* **Cross-Model Blind Auditing**: Route verification to an independent model instance with fresh context (ideally from a different model family). Provide only the Evaluation Contract, relevant spec, and proposed diff or artifact, yielding a binary `[PASS]` or `[FAIL]` verdict.
* **Periodic Memory & Harness Pruning**: Periodically review `STATE.md`, `GOST_STATE.md`, and project notes to resolve stale assumptions, prune dead rules, and prevent context bloat.

### Rules & Operating Guidelines (R)

#### Documentation & Communication Standard (Human-Facing Prose)

Apply this writing standard to all human-facing prose (`PRD.md`, `GOST_STATE.md`, `STATE.md`, `DECISIONSLOG.md`, `WORKHISTORYLOG.md`, `LESSONSLEARNED.md`, reports, and chat replies). Do not force prose rewrites onto source code, JSON trackers, or EARS requirement clauses:

1. Follow Aerospace, Security and Defence Industries Association of Europe Simplified Technical English 100 (ASD-STE100, Issue 9) at an 80% level: use active voice, simple verb tenses, procedural sentences of 20 words or fewer, descriptive sentences of 25 words or fewer, paragraphs of six sentences or fewer, and multi-word nouns of three words or fewer. Contractions and semicolons are fine. Do not use em dashes.
2. Spell out every acronym on first reference, followed by the acronym in parentheses if used again. Exception: "AI" never needs to be spelled out.
3. Always use the Oxford comma in every series of three or more items.
4. Preserve technical accuracy above brevity: copy commands, file paths, version numbers, license names, web addresses (URLs), and error strings character-for-character. Never drop conditions ("if," "unless," "only") or soften uncertainty hedges ("not verified," "untested," "vendor claim"). Do not claim formal dictionary-verified ASD-STE100 compliance.

#### Agent-to-Agent Communication (Caveman Compression)

For machine-to-machine execution envelopes, subagent handoffs, board posts, and inter-agent reports, use **Caveman Compression** to cut token overhead while keeping full technical accuracy:

* **Compressed Format**: Drop articles, filler, pleasantries, and hedging. Fragments are fine. Use short words. Keep technical terms, code, commands, paths, line ranges, binary verdicts (`[PASS]`, `[FAIL]`, `[done]`), and exact error strings unchanged. Never invent abbreviations. Pattern: `[thing] [action] [reason]. [next step].`
* **Full-Clarity Exceptions**: Switch immediately to complete, unambiguous sentences for:
  1. Security warnings, credential risks, or privacy alerts.
  2. Irreversible, destructive, or high-blast-radius actions requiring Reversibility Gate approval.
  3. Ambiguity, conflicting instructions, or conditional logic where omitting words could alter behavior.
* **Boundary**: Human-facing prose always stays at the ASD-STE100 ~80% standard.

#### Command by Negation

Delegate mission intent, operational boundaries, required evidence, and veto conditions. Subagents exercise full tactical initiative within those bounds without step-by-step micromanagement.

#### Ponytail 6-Rung Decision Ladder (Code & Technical Builds)

Before generating new code or complex structures, evaluate in order:

1. *YAGNI*: Does this feature or code really need to exist?
2. *Existing Codebase*: Does something already inside this project handle it?
3. *Standard Library or Native Platform*: Can a built-in language, browser, or OS feature handle it natively?
4. *Existing Dependency*: Does an already installed package cover it?
5. *One-Liner*: Can it fit cleanly in a simple single-line expression?
6. *Minimum Code*: Write minimal custom code.

*Safety Exclusions*: Never take shortcuts on problem understanding, input validation, data-loss error handling, security, or accessibility.

#### Flexible CLI-First Tooling Policy

Keep tool stacks simple and adaptable across project categories:

* Prefer native shell and CLI tools (such as `git`, `gh`, and native test runners) for stateless tasks.
* Package repeatable workflows as on-demand `SKILL.md` files rather than inflating `AGENTS.md`.
* Add Model Context Protocol (MCP) servers only when persistent state, missing CLIs, or managed authentication clearly justifies their token and maintenance overhead.

#### Progressive Disclosure

Limit active context depth to two levels. Expose compact indexes first; disclose full files on demand or by exception.

#### Milestone & Session-End GitHub Sync Checkpoint

When completing a milestone, finishing a significant change, or ending a file-changing work session in a Git-tracked project:

1. Update `STATE.md` with all seven minimum fields, current snapshot, and next single action.
2. Append any confirmed decisions made during the session to `DECISIONSLOG.md`.
3. Append verified changes and evidence to `WORKHISTORYLOG.md`.
4. If the project tracks `LESSONSLEARNED.md`, capture milestone defects, workflow wins, or closeout AAR notes.
5. Check `git status`, preview outgoing diffs (`git diff` and `git log --oneline @{u}..HEAD`), and prompt the Human Authorizer for permission before committing or pushing to GitHub. See [GITHUB-SYNC.md](./GITHUB-SYNC.md) for the full multi-machine pull, preview, branch, and pull-request runbook.

### Constraints & Circuit Breakers (C): Two-Turn Cache Purge

* **Subagent Thread Limit**: Maximum **2 corrective attempts per thread**. If a subagent fails to resolve a validation or evaluation error on its first retry turn, **hard-terminate that conversation thread**.
* **The Fresh-Start Loop**: Copy the raw error trace, open a **completely clean chat session**, and supply the error log as a fixed startup constraint on Turn 1. This breaks self-sabotage loops and context degradation.
* **Stall Counter**: Two consecutive execution cycles without monotonic progress (reducing open failing items or producing fresh passing evidence) trigger automatic human escalation.
* **Hard Budgets**: Enforce explicit circuit breakers for maximum token consumption, execution time caps, and cost ceilings.

## 4. Universal Project Initiation & Planning Directive

When initializing any project build using GOST-ARC v5.2, the executing agent MUST ensure all created Markdown documents follow OKF YAML frontmatter conventions, while project checklist tracking is maintained in machine-readable JSON (`initiation_checklist.json` or `feature_list.json`).

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "GOST-ARC Project Initiation Checklist",
  "version": "5.2.0",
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
      "task": "Draft Goal [G] and obtain explicit Human Authorizer sign-off in GOST_STATE.md (type: specification)",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 3,
      "task": "If classified as Software Build, complete pre-staging (PRD.md, EARS specs/, and feature_list.json)",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 4,
      "task": "Formulate SMART Objectives [O] and define project-appropriate Evaluation Design",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 5,
      "task": "Initialize OKF-formatted files: AGENTS.md (<150-200 lines) with File Map, one-line CLAUDE.md containing only @AGENTS.md, GOST_STATE.md, STATE.md, DECISIONSLOG.md, and WORKHISTORYLOG.md (plus optional LESSONSLEARNED.md)",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 6,
      "task": "Decompose Strategy [S] into lean Tactics [T] with explicit Evaluation Contracts",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 7,
      "task": "Enforce Reversibility Gate (DO vs. ASK FOR PERMISSION) and 2-turn Fresh-Start circuit breaker",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 8,
      "task": "Route verification to independent model family for blind PASS/FAIL audit",
      "completed": false,
      "evidence": null
    },
    {
      "step_id": 9,
      "task": "Update STATE.md, DECISIONSLOG.md (for confirmed decisions), WORKHISTORYLOG.md, and optional LESSONSLEARNED.md, then prompt Human Authorizer to sync milestones to GitHub",
      "completed": false,
      "evidence": null
    }
  ]
}
```

## Changes from v5.1

Every v5.1 core rule is preserved. The table below summarizes all v5.2 updates section by section.

| Section | Summary of Changes from v5.1 to v5.2 |
| :--- | :--- |
| **Header & Document-Wide** | Added explicit framing as an optional add-on framework for multi-agent engineering projects; unified all version markers to `v5.2` / `5.2.0` and updated date; removed all em dashes; standardized on `WORKHISTORYLOG.md` over deprecated work-log filenames; formatted `./PRD.md` as inline code to avoid broken relative links. |
| **Executive Summary** | Upgraded workspace continuity from three files to four required files (`GOST_STATE.md`, `STATE.md`, `DECISIONSLOG.md`, and `WORKHISTORYLOG.md`) plus the optional `LESSONSLEARNED.md` companion. |
| **Section 0** | Added **People in Projects (Optional & Lazy Activation)** covering solo zero-file starts, lazy activation on first collaborator, professional RACI roles, and work-safe Git privacy; preserved all project classification, EARS, JSON checklist, and Post-Implementation Reconciliation rules. |
| **Section 1** | Added **Antigravity `/swarm` Coordination Guidance** (no-code coordinator, disjoint file ownership, public briefs, one read-only verifier per two to four authors, approved role-to-model routing, and pointer to `gemini-agent-patterns`); preserved Separation of Powers and the Model Capability Tier Routing Matrix. |
| **Section 2** | Added verified tool-loading rules table with cited official sources while keeping the one-line `CLAUDE.md` (`@AGENTS.md`) bridge; added **File Map & Minimal File Management** referencing `_system/project-index.yaml`; upgraded continuity to **Four-File Continuity Architecture** adding append-only `DECISIONSLOG.md` plus optional `LESSONSLEARNED.md` milestone/AAR companion; added explicit **`STATE.md` Resume & Exit Rule** with all seven minimum fields; added **Personal Context Layer** on-demand pointers; added **Portable Skills Repository & Catalog Standard** with generic `skill-ai_skills` worked example and reinstall refresh rule. |
| **Section 3** | Added **Agent-to-Agent Communication (Caveman Compression)** with full-clarity exceptions while keeping human-facing prose at ASD-STE100 (~80%); updated **Milestone & Session-End GitHub Sync Checkpoint** for `STATE.md`, `DECISIONSLOG.md`, `WORKHISTORYLOG.md`, optional `LESSONSLEARNED.md`, outgoing preview, and [GITHUB-SYNC.md](./GITHUB-SYNC.md); preserved Reversibility Gate, Evaluation Design, Verification Execution Rules, Command by Negation, Ponytail 6-Rung Ladder, CLI-First Policy, Progressive Disclosure, and Two-Turn Cache Purge. |
| **Section 4** | Updated directive text to `GOST-ARC v5.2` and JSON `"version"` to `"5.2.0"`; updated step 5 to include File Map, exact `@AGENTS.md` `CLAUDE.md` bridge, `DECISIONSLOG.md`, and optional `LESSONSLEARNED.md`; updated step 9 to include `DECISIONSLOG.md` and optional `LESSONSLEARNED.md`. |
