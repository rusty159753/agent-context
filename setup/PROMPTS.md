---
type: reference
title: Everyday Prompts and Session Routines
version: 1.0.0
status: active
tags:
  - prompts
  - routines
  - scratchpad
  - lessons-learned
updated: 2026-12-18
---

# Everyday Prompts and Session Routines

Copy a prompt, replace any `{{placeholders}}`, and paste it into your agent or chat app.

## Everyday Prompt 1: Task Brief

Use this for any task taking more than a few minutes so the agent knows what "done" looks like before starting.

```text
Goal: {{What I want and why it matters}}
Context: {{Audience, existing work, and files to read first}}
Done looks like: {{Exact deliverable, format, length, and checks}}
Avoid: {{Mistakes or patterns to exclude}}
Verification: {{How to check the work before showing me}}

Before you start, ask up to five clarifying questions if anything is unclear.
```

## Everyday Prompt 2: Resume Work

```text
Read AGENTS.md, then STATE.md. Report where work stopped, the last decision, the next single action, and any blockers. Flag any file in the File Map whose updated: date is older than 90 days. Change nothing yet.
```

## Everyday Prompt 3: Handoff to a New Session

```text
We are switching to a fresh session. Update STATE.md (keeping all 7 fields and one-screen length) with current stage, last decision, next single action, blockers, and up to five files to read first. Append one verified entry to WORKHISTORYLOG.md citing exact files and checks.
```

## Everyday Prompt 4: Weekly Context Cleanup

```text
Audit my context folder and list:
1. Facts or updated: dates older than 90 days.
2. Any two files that contradict each other.
3. The same fact duplicated across multiple files.
4. Files that grew far past one page (especially AGENTS.md > 80 lines or me.md > 65 lines).
5. Anything resembling a password, API key, or unapproved third-party personal note.
Cite exact relative file paths and sections, and propose fixes. Change nothing until I approve.
```

## Everyday Prompt 5: Start a New Project

```text
I am starting a new project: {{One-line description}}. Copy AGENTS.md, CLAUDE.md, STATE.md, DECISIONSLOG.md, WORKHISTORYLOG.md, LESSONSLEARNED.md, and CLOSEOUT-CHECKLIST.md from {{path to project-starter}} into {{project folder}}, and create _build/ (working files) and project/ (final deliverables). Copy GOST_PLAN.md if this is a complex build using GOST-ARC v6.0.0 (and copy icm-starter/ only if we select the ICM build model). Leave PEOPLE.md out until someone else joins. Remove unused rows from the new project's AGENTS.md File Map. Link my context folder {{path to context folder}} inside the project's AGENTS.md, add the project to the external registry listed in PROJECTS.md (keep PROJECTS.md pointer-only if set to None), run the discovery interview before drafting Goal G-1, and draft the Verification Plan in GOST_PLAN.md before assigning any task.
```

## Everyday Prompt 6: Log a Settled Decision

```text
Record this decision in DECISIONSLOG.md using its 6-column append-only table:
- Decision: {{What I chose}}
- Options considered: {{Only options we actually discussed}}
- Reason: {{Why I chose it}}
- Decided by: {{My name}}
Do not edit earlier rows. Update STATE.md "Last decision" to match.
```

## Pause Session Prompt (Web Chat and Hybrid Safe)

Use this before closing a web chat or pausing mid-project so you can save state cleanly on disk:

```text
We are pausing this session. Output clean copy-paste Markdown blocks using our templates:
1. Updated STATE.md (all 7 fields, current status, next single action, today's updated: date).
2. One new dated entry for WORKHISTORYLOG.md listing completed work, files, and verification evidence.
3. One new row for DECISIONSLOG.md ONLY if I settled a real decision today.
Do not run shell or Git commands; output Markdown blocks only so I can save them.
```

## Weekly Scratchpad Cleanup Prompt (E-013)

Use this once a week when you capture daily notes in `agent-scratchpad.md`:

```text
Read agent-scratchpad.md. For each item under "Unsorted Captures":
1. Propose the exact target file (me.md, company.md, DECISIONSLOG.md, PROJECTS.md, or people/) and exact dated text (YYYY-MM-DD).
2. Flag any password, key, or unapproved third-party detail and tell me to delete it.
3. Change nothing until I approve. After I approve, apply the moves and clear approved items from agent-scratchpad.md.
```

## Milestone Lessons Learned and AAR Prompt (E-010)

Use this at every major milestone, hold gate, verifier failure, or project closeout:

```text
Review our recent work and logs for this milestone. Draft one or more new rows for LESSONSLEARNED-{user}.md (using the owner's actual filename) or project LESSONSLEARNED.md (LL-NNN) with Date, Project/Milestone, Category, Lesson/Insight, concrete Evidence (exact file paths or metrics), Workflow Change, and Status. If we are closing out the project, also draft the After Action Report (AAR) section using verified facts only. Show me the draft before writing.
```
