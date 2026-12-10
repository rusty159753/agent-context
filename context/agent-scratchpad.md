---
type: log
title: Agent Scratchpad for {{Owner}}
version: 1.0.0
status: active
tags:
  - scratchpad
  - capture
  - optional
updated: 2026-12-09
---

# Agent Scratchpad (`agent-scratchpad.md`)

> Guide: Optional on-demand file. Agents load this file **only** when you ask to capture a note or run weekly cleanup (zero token cost when unused). Keeping temporary notes here prevents bloating [./me.md](./me.md) and [./company.md](./company.md).

## Purpose

Drop quick daily thoughts, new facts, follow-ups, or unverified observations here without sorting them immediately. Once a week, run the **Weekly Scratchpad Cleanup Prompt** from `setup/PROMPTS.md` (in the starter repo) to route confirmed items to permanent files and clear the rest.

## Rules for Agents

1. **Zero idle load:** Do not read this file unless the user explicitly asks to capture, review, or sort scratchpad items.
2. **Propose before moving:** For each item during weekly cleanup, propose the exact target file (`./me.md`, `./company.md`, `./DECISIONSLOG.md`, `./PROJECTS.md`, or `./people/`) and exact text with today's date (`YYYY-MM-DD`).
3. **Require approval:** Move or delete nothing until the owner approves.
4. **Reject secrets:** Never write passwords, API keys, or account numbers here; if any appear, alert the owner to delete them immediately.

## Unsorted Captures

- {{YYYY-MM-DD}}: {{Scratchpad started (delete or replace with your first quick note)}}
