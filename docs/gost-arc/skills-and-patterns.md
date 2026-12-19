---
type: reference
title: GOST-ARC v6.0.0 Module - Skills, Discovery Interview, and Agent Patterns
version: 6.0.0
status: active
tags:
  - gost-arc
  - skills
  - discovery-interview
  - thinking-toolkit
  - lessons-learned
  - agent-patterns
updated: 2026-12-18
---

# GOST-ARC v6.0.0 Module: Skills, Discovery Interview, and Agent Patterns

Load this module when running the Discovery Interview, installing or checking recommended skills, invoking the Thinking Toolkit, or selecting an agent build pattern. Return to [../GOST-ARC-v6.0.0.md](../GOST-ARC-v6.0.0.md) for core governance rules.

## 1. Skill and Dependency Handling Rules

Apply these five rules to every skill or external dependency:

1. **Use Live Repository URLs, Then Pin:** Install from the canonical repository Uniform Resource Locator (URL) so the user gets the latest release, then pin the installed commit Secure Hash Algorithm (SHA) or tag in `DECISIONSLOG.md` (or `GOST_PLAN.md`).
2. **Ask Install Location:** Ask the user where to install a required skill. If the user gives no path, suggest the runtime's standard skills folder or (when using the `agent-context` repository) `agent-context-{user}\repos\<skill-name>` (where `{user}` is the owner's folder name; keep `repos/` in `.gitignore`).
3. **Ask Before Installing or Running Scripts:** Never install a skill, clone a repository, or execute a helper script without explicit Human Authorizer permission. Read every script before running it.
4. **No Paste Workaround for Chat-Only Apps:** If the user's environment cannot install skills or dependencies (such as a chat-only web app), tell the user directly to move to an Integrated Development Environment (IDE) or Command-Line Interface (CLI). Do not offer a manual paste workaround.
5. **Canonical Editing:** Edit skills only in their source repository, never directly inside installed runtime copies.

## 2. Verified Companion Skills Catalog (Checked `2026-12-18`)

All commands and paths below were copied from live repository `README.md` and `SKILL.md` files on `2026-12-18`:

| Skill | Purpose and Stage | Source URL and Verified Commit | Verified Install Command or Path |
| :--- | :--- | :--- | :--- |
| **`grill-me` and `grill-with-docs`** | Discovery interview before Goal draft (`grill-me` under `skills/productivity/`; `grill-with-docs` under `skills/engineering/`). | `https://github.com/mattpocock/skills` (`349eb107553f051004ac8fb48323ba4e0e804193`) | Claude Code: `claude plugin install mattpocock-skills@claude-plugins-official` ; Codex: `codex plugin marketplace add mattpocock/skills` then `codex plugin add mattpocock-skills@mattpocock` ; Gemini CLI: `gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity` and `--path skills/engineering` ; Universal: `npx skills@latest add mattpocock/skills -a <agent>` |
| **`skill-lessons-learned-aar`** | Recommended for all builds. Milestone lessons capture (`LESSONSLEARNED.md`) and Closeout After Action Review (AAR). | `https://github.com/rusty159753/skill-lessons-learned-aar` (`56e76167a3256978429a437d9ec0cc9900e6266f`) | `npx skills add rusty159753/skill-lessons-learned-aar -g -y` (or copy `skills/lessons-learned-aar/` into `.agents/skills/`, `.claude/skills/`, or `~/.gemini/config/skills/`). |
| **`thinking-toolkit`** | Available at every stage (planning, strategy, tactics, execution, verification, closeout) for strategic or operational framing. | `https://github.com/rusty159753/thinking-toolkit` (`b51ed53d2048bf34090cfe86caad131abf96f006`) | `git clone https://github.com/rusty159753/thinking-toolkit.git` then copy the inner `thinking-toolkit/` folder into `~/.claude/skills/thinking-toolkit/` or your agent's skills folder. |
| **`icm-architect`** | Scaffolds or restructures Interpretable Context Methodology (ICM) workspaces. | `https://github.com/RinDig/icm-architect` (`8bc2f5610d3843b3ffa31a142effe6b6337fef3c`) | Keep folder named `icm-architect` inside `~/.agents/skills/` (Codex, Gemini CLI), `~/.claude/skills/` (Claude Code), or run `gemini skills install https://github.com/RinDig/icm-architect.git`. |
| **`gemini-agent-patterns`** | Reference for 10 build patterns and optional Gemini 4 / Antigravity command mapping. | `https://github.com/rusty159753/gemini-agent-patterns` (`e8cf5fb0173895f67f3925390788a94f77523fb8`) | `npx skills add rusty159753/gemini-agent-patterns` (or `git clone https://github.com/rusty159753/gemini-agent-patterns.git` and copy to your skills directory). |

## 3. Discovery Interview Procedure (Before Drafting the Goal)

Run the Discovery Interview before drafting `G-1` in `GOST_PLAN.md`:

- **Use `grill-me`** for plans, workflows, or ideas that need sharp decisions.
- **Use `grill-with-docs`** when the project needs a shared `GLOSSARY.md` (ubiquitous domain terms, zero implementation details) and recorded Architecture Decision Records (ADRs) under `docs/adr/` for hard-to-reverse trade-offs.
- **Manual Invocation Rule:** Both `grill-me/SKILL.md` and `grill-with-docs/SKILL.md` set `disable-model-invocation: true`. In tools that enforce this flag, tell the user to type `/grill-me` or `/grill-with-docs` directly.
- **Plain Fallback (Derived from `skills/productivity/grilling/SKILL.md`):** If the skill is not installed or cannot be invoked, run the fallback directly:
  1. Map the project as a decision tree where settled decisions unlock downstream questions.
  2. Look up all inspectable facts (files, tools, existing docs) yourself; never ask the user for facts you can verify.
  3. Ask one question at a time (or one numbered frontier round of independent questions), giving a clear recommended answer worded so "yes" accepts it.
  4. Wait for the user's answers, update the decision tree, and repeat until every open branch is settled and the user confirms shared understanding.
- **Required Outputs:** Write the settled Goal draft into `GOST_PLAN.md`, write agreed terms into `GLOSSARY.md` (if needed), and log settled choices in `DECISIONSLOG.md`.

## 4. Lessons Learned and Thinking Toolkit Triggers

- **Lessons Learned (`skill-lessons-learned-aar`):** Retrieve active rows from `LESSONSLEARNED.md` before starting a phase or verification gate. Capture new `LL-NNN` rows (with concrete evidence paths) at every milestone gate and after any defect, verifier rejection, or circuit-breaker reset. Run the Closeout AAR after all Objectives pass.
- **Thinking Toolkit (`thinking-toolkit`):** Available at planning, strategy, tactics, execution, verification, and closeout. Trigger when:
  1. The user says they feel lost, stuck, or overwhelmed, or that the problem is too complex to find a way forward.
  2. A circuit breaker fires and the root cause is unclear framing rather than a simple execution error.
  Note that `thinking-toolkit/SKILL.md` sets `disable-model-invocation: true` (in Claude Code, tell the user to type `/thinking-toolkit`). After installing (with permission) and running the matching frameworks (1 to 3 from its 10-framework library), record the resulting plan changes in `GOST_PLAN.md` and the settled choice in `DECISIONSLOG.md`.

## 5. Model-Agnostic Build Patterns (10-Pattern Selection Matrix)

**Golden Rule: Start Simple.** Begin with a single model call if one prompt solves the task. Use Single Agent (`01`) when tools or multi-step work are needed. Add multi-agent complexity only when tool overload, conflicting roles (author vs. verifier), or cost and latency boundaries require it.

The agent reads `gemini-agent-patterns`, selects the pattern matching the build design, explains the reason, obtains Human Authorizer approval, and records it in `DECISIONSLOG.md`. Any model or tool family can execute these 10 patterns:

| # | Pattern | Core Mechanic | Pick When | Skip When |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Single agent** | One agent runs a tool loop until done or capped | Multi-step task with external data and a small tool set | One call suffices, or tool count causes bad picks |
| **02** | **Sequential** | Fixed linear stages with structured handoffs | Stage order never changes and low cost matters | Steps branch dynamically or run concurrently |
| **03** | **Parallel** | Deterministic fan-out to concurrent workers, single merge | Independent slices on one input; latency matters | Steps depend on prior results |
| **04** | **Loop** | Repeat act/check cycle until an objective exit check passes | Cheap passes with deterministic pass/fail exit state | No clear exit condition or wrong pass causes damage |
| **05** | **Review and critique** | Generator produces; independent read-only critic audits (max 2 revise rounds) | Downstream errors are costly and clear rules exist | Speed beats accuracy or criteria are subjective |
| **06** | **Iterative refinement** | Writer and reviewer improve one artifact across scored passes | Long, complex deliverable with a scorable quality bar | One good pass suffices |
| **07** | **Coordinator** | Central router classifies requests and delegates to specialists | Inputs vary dynamically and specialists own distinct tools | All inputs follow one fixed path |
| **08** | **Hierarchical decomposition** | Root splits open-ended goal into leads and leaf workers (`depth <= 3`) | Ambiguous goal splits into branches and quality beats speed | Task fits one flat plan or budget is tight |
| **09** | **Swarm** | Peer specialists debate or build concurrently with shared board and read-only verifier | Competing constraints or parallel multi-file builds need coordination | A single agent or fixed pipeline suffices |
| **10** | **Human in the loop** | Pause at checkpoint with a risk brief for human approval or edit | Action is irreversible, regulated, or needs human judgment | Step is low-risk, reversible, and unattended |

## 6. Optional Runtime Section: Google Gemini (Neon) and Antigravity

*(This section is optional. Users on Claude Code, OpenAI Codex, Cursor, or other runtimes apply the same 10 patterns above using their platform's native orchestration primitives.)*

When running on Google Gemini 4 (`Hydrogen`, `Neon`, `Carbon`) inside Google Antigravity, map the approved pattern to its Antigravity command using `gemini-agent-patterns/references/antigravity-execution.md`:

| Pattern | Antigravity Command / Primitive | Workspace Isolation and Routing Notes |
| :--- | :--- | :--- |
| **01 Single agent** | Standard session, `/goal`, or `/plan` + Execute | Use `/goal` for clear unattended exit criteria; `/plan` for read-only planning first. |
| **02 Sequential / 03 Parallel / 04 Loop** | `/run-workflow` (`pipeline()`, `parallel()`, Python loop) | Enforce caps in Python; set per-agent `model` (`flash_lite`, `flash`, `pro`) and `workspace="share"` for concurrent writes. |
| **05 Review and critique / 06 Refinement** | `/boost` or `/swarm` read-only verifier | Assign 1 read-only verifier (`workspace="inherit"`) per 2 to 4 authors; verifiers never edit deliverables. |
| **07 Coordinator / 09 Swarm** | `/swarm` | No-code coordinator posts public `@name` briefs; authors use `workspace="share"` or `"branch"` with disjoint file paths; inspect `swarm{action:"models"}` and get user approval before pinning per-worker models; switch waiting workers via `swarm{action:"model"}` only for quota fallback. |
| **08 Hierarchical decomposition** | `/teamwork` | Reserve for multi-milestone, hours-to-days campaigns using structured artifacts. |
| **10 Human in the loop** | `/plan`, `/grill-me`, or `/plan /grill-me` | Combine Socratic interview with a read-only plan and explicit `Proceed` gate. |
