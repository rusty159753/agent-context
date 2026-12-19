---
type: reference
title: Agent Context Starter Kit
version: 1.0.0
status: active
tags:
  - readme
  - onboarding
  - agent-context
  - starter-kit
updated: 2026-12-18
---

# Agent Context Starter Kit

`agent-context` is a plain-text Markdown starter kit that gives any AI assistant reliable facts about you, your organization, your tools, and your projects. You do not need to write code to use it.

## 15-Minute Start (Fast Track)

Short on time? Copy the top-level files from `context/` (plus `.gitignore` and `.gitattributes`) into your private folder, then fill just three files first:

1. [context/AGENTS.md](./context/AGENTS.md): The entry rules and file map every agent reads first.
2. [context/me.md](./context/me.md): Your role, priorities, handoffs, and "Ask first / Decide yourself" limits.
3. [context/STATE.md](./context/STATE.md): Your live resume point so any fresh session picks up cleanly.

- **Fast start time:** About **15 minutes** to copy the top-level `context/` files (so zero sibling links break, leaving `CLAUDE.md` untouched and optional files as drafts), fill these three files, and run your first resume check.
- **Full setup time:** About **60 to 120 minutes** across one or two sessions to complete `company.md`, `HARDWARE.md`, `SOFTWARE.md`, `taste.md`, `PROJECTS.md`, and a separate 20-minute voice session for `voice.md`.

## Repository Layout

| Path | What it holds | When you use it |
|---|---|---|
| [START-HERE.md](./START-HERE.md) | Step-by-step setup for web chat apps, local tools, and hybrid workflows | Day 1 onboarding |
| `context/` | Core personal and organizational templates (`AGENTS.md`, `me.md`, `company.md`, logs, `people/`) | Copy once into your private folder |
| `setup/` | Copy-paste prompts ([SETUP-INTERVIEW-PROMPT.md](./setup/SETUP-INTERVIEW-PROMPT.md), [VOICE-INTERVIEW-PROMPT.md](./setup/VOICE-INTERVIEW-PROMPT.md), [CHAT-APPS.md](./setup/CHAT-APPS.md), [PROMPTS.md](./setup/PROMPTS.md)) | Setup and weekly routines |
| `project-starter/` | Self-contained project kit starting at [project-starter/AGENTS.md](./project-starter/AGENTS.md) (`GOST_PLAN.md`, `CLOSEOUT-CHECKLIST.md`, optional `icm-starter/`) | Copy into each new project |
| `docs/` | Suggested [GOST-ARC-v6.0.0.md](./docs/GOST-ARC-v6.0.0.md) framework (plus `docs/gost-arc/` modules) for complex builds and [GITHUB-SYNC.md](./docs/GITHUB-SYNC.md) sync runbook | Complex builds or multi-machine sync |
| [LICENSE.md](./LICENSE.md) | Creative Commons Attribution 4.0 International (CC BY 4.0) | Before sharing or adapting templates |

Inside `context/`, optional [context/agent-scratchpad.md](./context/agent-scratchpad.md) supports quick daily capture (zero token cost unless invoked), [context/taste.md](./context/taste.md) sets your non-writing quality bar, and [context/LESSONSLEARNED-{user}.md](./context/LESSONSLEARNED-{user}.md) is the template you copy and rename with your name (`LESSONSLEARNED-<your-name>.md`) on first customization to record cross-project lessons and After Action Reports (AARs).

## Core Rules Before You Begin

- **Folder naming rule:** Name your customized private folder to identify who or what it serves using `agent-context-{company, organization, project, agent name, personal}` (for example: `agent-context-personal`, `agent-context-acme`, or `agent-context-hermes`). Pick this name up front (or rename it right after setup).
- **One repository per organization:** Keep one [context/company.md](./context/company.md) per repository and maintain one separate repository per organization. Never mix facts, pricing, or client rules from two businesses inside one repo.
- **Secrets and skill clones stay out:** Never store passwords, Application Programming Interface (API) keys, tokens, or account numbers in Markdown files. Keep [.gitignore](./.gitignore) and [.gitattributes](./.gitattributes) in place (including `repos/` if you install third-party skills under `agent-context-{user}\repos`).

## Supported Tools

| Tool | How it reads your context | Setup notes |
|---|---|---|
| **Google Antigravity** | Reads `AGENTS.md` natively | Open your customized folder, or point `~/.gemini/AGENTS.md` to it |
| **Cursor** | Reads `AGENTS.md` natively | Open your customized folder directly or add a `.cursor/rules/` pointer |
| **OpenAI Codex CLI** | Reads `AGENTS.md` natively | Run `codex` inside your folder, or point `~/.codex/AGENTS.md` to it |
| **Claude Code** | Reads [context/CLAUDE.md](./context/CLAUDE.md) (`@AGENTS.md`) | Keep the exact one-line `CLAUDE.md` file beside `AGENTS.md` |
| **Gemini CLI** | Reads `GEMINI.md` by default | Set `"context": { "fileName": ["AGENTS.md", "GEMINI.md"] }` in `~/.gemini/settings.json` |
| **GitHub Copilot** | Reads `AGENTS.md` natively | Open your customized folder in Visual Studio Code |
| **ChatGPT, Claude.ai, Gemini Web** | No local disk access | Follow [setup/CHAT-APPS.md](./setup/CHAT-APPS.md) (Project Instructions and Gems) |

## Verify Your Setup

After your 15-minute start or full interview, open a fresh session in your customized folder and ask:

```text
Resume my starter setup. Which file should you read first, and what next single action does it give?
```

Compare the answer with your actual `STATE.md`. Check every edited file to verify that facts are correct, `> Guide:` lines are removed, and unknown items use `TODO(...)` or `{{...}}` rather than guesses.

## Upgrading From Future Template Releases (Diff-Before-Copy)

Never overwrite your customized folder or pull public template history into your private repository. To adopt later template improvements:

1. Download the newer `agent-context` release into a separate temporary folder.
2. Ask your AI agent to compare the new templates against your customized files and list proposed improvements by file and section.
3. Copy only the specific structural changes you approve, then verify your facts, links, and `updated:` dates.

## Next Step

Open [START-HERE.md](./START-HERE.md) to choose Track A (web chat apps), Track B (local CLI/IDE tools), or Hybrid mode.
