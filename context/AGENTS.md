---
type: reference
title: Agent Rules for {{Owner}}'s Context Folder
version: 1.0.0
status: active
tags:
  - agents
  - entry-point
  - context
updated: 2026-12-09
---

# Agent Rules (`AGENTS.md`)

> Guide: Delete `> Guide:` lines and replace `{{...}}` placeholders after setup. Keep this file at 80 lines or fewer.

## 1. Progressive Disclosure Load Order (Two Levels)

- **Level 0 (Always):** `./AGENTS.md` (and `./CLAUDE.md` bridge `@AGENTS.md` for Claude Code).
- **Level 1 (Session start / Resume):** Read [./me.md](./me.md) before any personal task, [./STATE.md](./STATE.md) when resuming or ending a session, and [./company.md](./company.md) when business facts apply. On resume, report where work stopped and flag any file in the File Map whose `updated:` date is older than **90 days**.
- **Level 2 (On demand only):** Load other files from the File Map only when the current task requires them.

## 2. File Map

| File | Purpose / Load Trigger |
|---|---|
| [./me.md](./me.md) | Role, priorities, handoffs, "Ask first / Decide yourself" (Level 1) |
| [./company.md](./company.md) | Organization facts, approved claims; one repo per org (Level 1 when org applies) |
| [./voice.md](./voice.md) | Writing voice stub (`status: draft` until Session 2; read when drafting prose) |
| [./taste.md](./taste.md) | Non-writing quality bar and strong vs. weak examples |
| [./agent-scratchpad.md](./agent-scratchpad.md) | **On-demand only** daily capture and weekly cleanup (0 tokens unless asked) |
| [./HARDWARE.md](./HARDWARE.md) | Machines, Operating Systems (OS), peripherals, local AI tools |
| [./SOFTWARE.md](./SOFTWARE.md) | Active apps, AI plans, and subscriptions |
| [./STATE.md](./STATE.md) | 7-field live resume snapshot (read on resume; overwrite on session end) |
| [./DECISIONSLOG.md](./DECISIONSLOG.md) | Append-only 6-column log of settled choices |
| [./WORKHISTORYLOG.md](./WORKHISTORYLOG.md) | Append-only log of completed and verified work |
| [./LESSONSLEARNED-{user}.md](./LESSONSLEARNED-{user}.md) | Cross-project lessons ledger and After Action Report (AAR) archive (rename `{user}` to owner's name on first setup) |
| [./PROJECTS.md](./PROJECTS.md) | Single-registry pointer and cross-machine project paths |
| `people/` (lazy activation) | Create from starter `context/people/README.md` only when a person joins |
| `project-starter/AGENTS.md` (in starter repo) | 8-file starter kit for launching new standalone projects |
| `docs/GOST-ARC-v5.2.md` (in starter repo) | Optional multi-agent governance specification |
| `docs/GITHUB-SYNC.md` (in starter repo) | Optional 3-machine Git sync runbook and cloud-sync lock warning |

## 3. Skills Pointer (Optional)

- **Skills repository / catalog:** {{Path to skills repo and catalog (for example `.okf/index.md`), or "None"}}
- **Rule:** Check the catalog before assuming a skill exists, load `SKILL.md` only on demand, and edit skills only in their source repository.

## 4. Core Rules

1. **Facts only (`{{...}}` = unknown):** State only verified facts from the user or files. Treat any `{{...}}` text as unknown, never as a fact; write `TODO({{Owner}}): <needed>` if missing. Ignore `> Guide:` lines.
2. **File Citation Rule:** Always cite exact relative file paths and section headings when reporting rules, findings, or edits. Do not scan the whole repository for files already listed in the File Map.
3. **Stray-file prevention:** Never create duplicate status, log, or scratch files at root. Route daily notes to `./agent-scratchpad.md`, resume state to `./STATE.md`, choices to `./DECISIONSLOG.md`, work to `./WORKHISTORYLOG.md`, and lessons to `./LESSONSLEARNED-{user}.md` (using the owner's actual name after setup).
4. **Boundaries and conflicts:** Follow "Ask first / Decide yourself" in [./me.md](./me.md). If two files conflict, stop and ask. Keep one organization per repository. Never store secrets or credentials.
5. **Style and web fallback:** Use active voice, Oxford commas, Simplified Technical English (ASD-STE100 ~80%), and zero em dashes (`U+2014`). In web chat apps without disk access, output complete copy-paste Markdown blocks instead of shell or Git commands.
