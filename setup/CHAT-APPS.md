---
type: reference
title: Using Agent Context with Web and Mobile Chat Apps
version: 1.0.0
status: active
tags:
  - chat-apps
  - track-a
  - mobile
  - setup
updated: 2026-12-09
---

# Using Agent Context with Web and Mobile Chat Apps

Web and mobile chat apps (**ChatGPT**, **Claude.ai**, and **Gemini Web**) cannot read files on your local disk directly. You use the same Markdown files, keep your own master folder, and load copies into Projects or Gems.

## 1. File-Based Agents vs. Chat Apps

| Topic | File-based agents (Antigravity, Cursor, Claude Code, Codex) | Chat apps (ChatGPT, Claude.ai, Gemini Web) |
|---|---|---|
| Reading files | Read `AGENTS.md` and linked files directly | You upload files or paste Markdown text |
| Updating files | Edit files on disk | Output copy-paste Markdown blocks; you save them |
| `CLAUDE.md` bridge | Required for Claude Code | Not needed |
| Instruction limit | Reads full files on demand | Always-on instructions have strict character caps |

## 2. Where to Keep Your Master Copy

- **Computer:** A private folder outside OneDrive or iCloud (see [../START-HERE.md](../START-HERE.md)).
- **Phone or tablet only:** Create one folder in your notes app or cloud drive (for example, `agent-context-personal`) with one note or `.md` file per template (`AGENTS.md`, `me.md`, `STATE.md`, `company.md`). Treat that folder as your single master copy.

## 3. Always-On Instructions (<1,400-Character Limit)

Many chat apps enforce tight character limits on account-wide custom instructions (for example, ChatGPT's 1,500-character limit per field on Free/Go plans). Keep any always-on custom instruction summary **under 1,400 characters** so it fits cleanly across all tiers.

Paste your `me.md` and `AGENTS.md` into a chat and use this prompt once to generate your short summary:

```text
Read my me.md and AGENTS.md. Write a summary under 1,400 characters for my chat app's always-on custom instructions. Include only: my role, top priorities, answer format, zero em dashes, Oxford comma rule, and what you must ask me before doing. Include zero secrets and zero third-party details.
```

## 4. Platform Setup (Projects and Gems)

1. **ChatGPT Projects:** Create a Project, paste your customized `AGENTS.md` into **Project Instructions**, and upload your filled files (`me.md`, `company.md`, `STATE.md`, `HARDWARE.md`, `SOFTWARE.md`, `taste.md`, `DECISIONSLOG.md`, and `voice.md` when active).
2. **Claude.ai Projects:** Create a Project, paste your customized `AGENTS.md` into **Project Instructions**, and upload the same filled files to **Project Knowledge**.
3. **Gemini Gems:** Create a Gem, paste your customized `AGENTS.md` into the Gem instructions, and attach or link the same filled files. (Check current Google help notes if your account uses Gemini skills or updated Gem storage.)

## 5. `project-AGENTS.md` Collision Guard

When you create a separate ChatGPT Project, Claude.ai Project, or Gemini Gem for a dedicated project built from `project-starter/`:

- Paste `project-starter/AGENTS.md` into **Project Instructions**, **or**
- Upload it renamed as **`project-AGENTS.md`** so it never collides with or overwrites your root `AGENTS.md`.

Upload that project's `STATE.md`, `DECISIONSLOG.md`, `WORKHISTORYLOG.md`, and optional `LESSONSLEARNED.md` alongside it.

## 6. Sync and Monthly Refresh Cadence

- **Same-day reverse sync:** Whenever a chat app updates a file or decision, paste the updated Markdown into your master copy the same day and bump `updated:`.
- **Pause before closing long chats:** Use the **Pause Session Prompt** in [PROMPTS.md](./PROMPTS.md) so the chat outputs copy-paste updates for `STATE.md` and `WORKHISTORYLOG.md` without trying to run shell commands.
- **Monthly refresh:** Once a month, re-upload changed `me.md`, `company.md`, `voice.md`, or `STATE.md` files into your web Projects and Gems so your workspace never drifts.
