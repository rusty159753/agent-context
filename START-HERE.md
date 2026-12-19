---
type: reference
title: Start Here - Setup Tracks and Day 1 Copy Guide
version: 1.0.0
status: active
tags:
  - start-here
  - onboarding
  - track-a
  - track-b
updated: 2026-12-18
---

# Start Here

Follow this guide to set up your customized context folder without leaking secrets, breaking Git sync, or hitting a two-hour wall on Day 1.

> [!IMPORTANT]
> **Storage and Privacy Rules Before Copying Anything:**
> 1. **Cloud-Sync `.git` Warning:** Windows OneDrive Known Folder Move often syncs `Desktop` and `Documents` automatically, and macOS iCloud Drive can sync them too. Cloud-synced `.git` folders risk `.git/index.lock` errors and conflicted copies. Store your customized folder **outside** cloud-synced directories (for example, `C:\Users\<username>\src\agent-context-personal` on Windows, creating the `src` folder first, or `~/src/agent-context-personal` on macOS) if you use local CLI/IDE tools or Git. See [docs/GITHUB-SYNC.md](./docs/GITHUB-SYNC.md).
> 2. **One Repository Per Organization:** Keep one [context/company.md](./context/company.md) per repository and create a separate repository for each distinct organization so business facts never leak across companies.
> 3. **Never Publish Filled Files Publicly:** Keep customized copies local or in a private repository. Never store passwords, API keys, or private phone numbers in tracked Markdown.

## 1. Day 1 Copy Scope and Folder Naming

Create a fresh private folder outside cloud sync using the naming pattern `agent-context-{company, organization, project, agent name, personal}` (examples: `agent-context-personal`, `agent-context-acme`, `agent-context-hermes`). On Windows, put it in a path such as `C:\Users\<username>\src\agent-context-personal` (creating `src` first if needed); on macOS, use `~/src/agent-context-personal`. Naming it up front prevents stale paths in `HARDWARE.md` (if you used a temporary name, rename the folder right after setup).

Copy [.gitignore](./.gitignore), [.gitattributes](./.gitattributes), and **all top-level files inside `context/`** (`AGENTS.md`, `CLAUDE.md`, and the `*.md` templates) straight into the root of your new folder. Do **not** copy `context/people/` on Day 1 (`people/` stays empty until another person joins, and `context/people/EXAMPLES.md` remains in `agent-context/`).

- **15-Minute Fast Start (Fill Only 3 Files Day 1):**
  - Fill only `AGENTS.md`, `me.md`, and `STATE.md` (leave `CLAUDE.md` untouched for Claude Code, and leave the other copied templates unedited as drafts so zero sibling links break).
- **Full Day 1 Context (Fill Now or This Week):**
  - Fill `company.md`, `HARDWARE.md`, `SOFTWARE.md`, `taste.md`, and `PROJECTS.md`, plus initialize `DECISIONSLOG.md`, `WORKHISTORYLOG.md`, `LESSONSLEARNED-{user}.md` (renamed to `LESSONSLEARNED-<your-name>.md`), and optional `agent-scratchpad.md` (zero token cost unless invoked).
- **Session 2 (Capture Later):**
  - `voice.md` stays `status: draft` until you run [setup/VOICE-INTERVIEW-PROMPT.md](./setup/VOICE-INTERVIEW-PROMPT.md).
- **Leave in `agent-context/` Until Needed:**
  - `setup/`, `docs/`, `LICENSE.md`, `project-starter/` (copy into each new project), and `context/people/EXAMPLES.md`.

## 2. Folder Rename Check (Post-Setup)

If you started with a temporary folder name during setup, rename your customized root folder now using `agent-context-{company, organization, project, agent name, personal}` and update `Local Context Path` in `HARDWARE.md` if needed.

## 3. Choose Your Setup Track

### Track A: Web Chat Apps (ChatGPT Projects, Claude.ai Projects, Gemini Gems)

Use Track A if you work in a browser or phone app without terminal access.

1. Keep your local folder (or a private cloud notes folder if phone-only; see [setup/CHAT-APPS.md](./setup/CHAT-APPS.md)) as your master copy.
2. Start a fresh chat, attach the blank files you want to fill (`me.md`, `STATE.md`, and optionally `company.md`, `HARDWARE.md`, `SOFTWARE.md`, `taste.md`), and paste the prompt from [setup/SETUP-INTERVIEW-PROMPT.md](./setup/SETUP-INTERVIEW-PROMPT.md).
3. Save the completed Markdown drafts back to your master copy.
4. Set up your reusable workspace:
   - **ChatGPT:** Create a Project, paste your customized `AGENTS.md` into **Project Instructions**, and upload your filled files (`me.md`, `company.md`, `STATE.md`, `HARDWARE.md`, `SOFTWARE.md`, `taste.md`, `DECISIONSLOG.md`, and `voice.md` once active).
   - **Claude.ai:** Create a Project, paste your customized `AGENTS.md` into **Project Instructions**, and upload the same files to **Project Knowledge**.
   - **Gemini Web:** Create a Gem, paste your customized `AGENTS.md` into the Gem instructions, and attach or link the same files.
5. **Project-AGENTS.md Collision Guard:** When creating a separate ChatGPT Project, Claude.ai Project, or Gemini Gem for a specific project, paste [project-starter/AGENTS.md](./project-starter/AGENTS.md) into Project Instructions, or upload it renamed as `project-AGENTS.md` so it never collides with your root `AGENTS.md`.
6. **Monthly Refresh:** Once a month, re-upload changed `me.md`, `company.md`, `voice.md`, or `STATE.md` files to your web Project or Gem.

### Track B: Local CLI and IDE Tools

Use Track B for **Google Antigravity**, **Cursor**, **Claude Code**, **OpenAI Codex CLI**, **Gemini CLI**, or **GitHub Copilot**.

1. Copy the Day 1 files into your local folder (outside OneDrive or iCloud).
2. Confirm how your tool loads `AGENTS.md`:
   - **Antigravity, Cursor, Codex CLI, Copilot:** Read `AGENTS.md` directly.
   - **Claude Code:** Reads `CLAUDE.md` (`@AGENTS.md`) to load `AGENTS.md`. On Windows, Claude Code requires Git for Windows (Git Bash).
   - **Gemini CLI:** Configure `"context": { "fileName": ["AGENTS.md", "GEMINI.md"] }` in `~/.gemini/settings.json`.
3. Open your tool in three steps:
   - **Step 1:** Open PowerShell (Windows) or Terminal (macOS), or launch Antigravity or Cursor.
   - **Step 2:** Move to your folder (`cd C:\Users\<username>\src\agent-context-personal` or `cd ~/src/agent-context-personal`), or open the folder in your IDE.
   - **Step 3:** Paste the prompt from [setup/SETUP-INTERVIEW-PROMPT.md](./setup/SETUP-INTERVIEW-PROMPT.md) and answer one question at a time.

### Hybrid Workflow (Both Web Chat and Local Tools)

1. Treat your local folder (or private Git repo) as the **single source of truth**.
2. Run local CLI/IDE agents directly in that folder, and upload copies of your filled files to Track A Projects or Gems.
3. **Same-Day Reverse Sync:** Whenever a web chat session changes a plan, profile, or decision, paste the updated Markdown back into your local master files the same day.

## 4. Next Steps After Day 1

1. Run the fresh-session **"Verify your setup"** check in [README.md](./README.md).
2. Capture your real writing style later in a separate 20-minute session using [setup/VOICE-INTERVIEW-PROMPT.md](./setup/VOICE-INTERVIEW-PROMPT.md).
3. Use [setup/PROMPTS.md](./setup/PROMPTS.md) for daily briefs, session handoffs, weekly scratchpad cleanup, and milestone After Action Reports.
4. Adopt [docs/GOST-ARC-v6.0.0.md](./docs/GOST-ARC-v6.0.0.md) (and its on-demand `docs/gost-arc/` modules) when you run complex builds.
