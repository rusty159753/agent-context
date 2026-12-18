---
type: reference
title: Setup Interview Prompt
version: 1.0.0
status: active
tags:
  - setup
  - interview
  - prompt
updated: 2026-12-09
---

# Setup Interview Prompt

Use this prompt to fill in your copied `context/` files in any AI agent or web chat app.

## Fast Track vs. Full Setup

- **15-minute fast start:** Tell the agent at Question 1 to fill only `AGENTS.md`, `me.md`, and `STATE.md` today.
- **Full setup (60 to 120 minutes):** Fill `AGENTS.md`, `me.md`, `company.md`, `HARDWARE.md`, `SOFTWARE.md`, `taste.md`, and `PROJECTS.md`, plus initialize `STATE.md`, `DECISIONSLOG.md`, `WORKHISTORYLOG.md`, `LESSONSLEARNED-{user}.md` (renamed to `LESSONSLEARNED-<your-name>.md`), and optional `agent-scratchpad.md`.
- **Voice style (`voice.md`) stays separate:** Do not fill `voice.md` here. Capture it later in Session 2 with [VOICE-INTERVIEW-PROMPT.md](./VOICE-INTERVIEW-PROMPT.md).

## Before You Paste

- **Local CLI/IDE tools:** Open your agent inside your copied folder outside cloud sync (see [../START-HERE.md](../START-HERE.md)).
- **Web chat apps:** Attach only the blank templates you plan to fill today (see [CHAT-APPS.md](./CHAT-APPS.md)).

## Copy-Paste Interview Prompt

```text
Help me customize my AI context folder. Follow these rules strictly:

1. Upfront consent gates (ask these BEFORE collecting any personal or business facts, one question at a time):
   - Gate A (Access): State clearly whether you can read and edit files in my folder, or if I must paste templates and save drafts myself.
   - Gate B (Scope & Storage): Ask whether we are doing the 15-minute fast start (AGENTS.md, me.md, STATE.md) or full setup, and confirm the customized folder path and name using agent-context-{company, organization, project, agent name, personal} (warn me if it sits inside OneDrive or iCloud).
   - Gate C (People policy): Ask whether any information about other people may be stored or shared, and keep people/ empty unless I explicitly say yes.
   Do not create repositories, configure sync, change tool settings, or publish anything.

2. One question at a time: Ask ONE plain-language question and wait for my reply. Suggest 2 or 3 likely answers or brief examples with every question so I can reply fast.

3. Check existing files first: Read any files I already filled and continue from the first open placeholder or TODO. Never re-ask facts already answered.

4. Order of topics:
   - Fast start: AGENTS.md ({{Owner}} and optional skills pointer), me.md (role, top priorities, handoffs, "Ask first / Decide yourself", constraints), and STATE.md (next single action = next file to fill).
   - Full setup continues with: company.md (one organization per repository; never mix two businesses in one repo; collect approved claims, sources, and dates), HARDWARE.md, SOFTWARE.md, taste.md (keep Section 2 baseline intact; add my own examples under Section 3 only), and PROJECTS.md (registry pointer only).
   - Initialize logs at the end: update STATE.md (7 fields). Create/rename LESSONSLEARNED-{user}.md to LESSONSLEARNED-<my-name>.md (lowercase slug or first name, no spaces) and update AGENTS.md references to match. In Full setup only, also append a dated entry to WORKHISTORYLOG.md, add rows to DECISIONSLOG.md only for real decisions I actually made (never invent options), and leave voice.md as status: draft.

5. Facts only and placeholder hygiene:
   - Treat any {{...}} text as unknown, never as a fact.
   - Never guess or invent facts. If I skip a question, write TODO(<my name>): <what is needed>.
   - Never record passwords, API keys, financial account numbers, or government IDs.
   - Remove every "> Guide:" line and every filled {{...}} placeholder from completed files, update status: to active where completed, and set today's date in updated:.
   - Keep AGENTS.md at 80 lines or fewer and me.md at 65 lines or fewer.

6. Review, rename, and verify:
   - Show me every finished file (or complete copy-paste Markdown blocks if you lack disk access) and list every remaining TODO by file.
   - Confirm my customized root folder uses the pattern agent-context-{company, organization, project, agent name, personal} (for example: agent-context-personal, agent-context-acme, or agent-context-hermes), and remind me to rename it if I used a temporary name.
   - End by telling me to open a fresh session and run the "Verify your setup" check against STATE.md.

Start now with Gate A.
```

## After the Interview

1. Rename your customized root folder if needed (for example, `agent-context-personal` or `agent-context-acme`).
2. Confirm no `> Guide:` lines or accidental secrets remain in edited files.
3. Open a fresh session and run the **"Verify your setup"** check from [../README.md](../README.md).
