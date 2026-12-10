---
type: reference
title: Project Registry Pointer and Machine Paths
version: 1.0.0
status: active
tags:
  - projects
  - registry
  - starter-template
updated: 2026-12-09
---

# Project Registry Pointer and Machine Paths

> Guide: Keep this file as a pointer only. Do not maintain a second competing project list here. Treat any `{{...}}` placeholder as unknown.

## Authoritative Registry

- **Authoritative registry location:** `{{Path or URL to existing approved project registry, or "None"}}`
- **Registry owner:** `{{Owner name or role}}`
- **How to use:** Look up the project identifier and entry path in the authoritative registry. Resolve the base folder for the current machine using the table below, then read that project's `AGENTS.md` and `STATE.md`.
- **If no registry exists:** Leave the registry location as `None` and open each requested project directly by path.

## Multi-Machine Base Paths

Keep one stable project identifier in the registry and store project paths relative to the approved base folder on each machine. Never commit private local usernames or secret paths to a public repository.

| Machine ID (from `HARDWARE.md`) | Operating System | Base Projects Folder | Local Git Clone Root | Sync or Lock Notes |
|---|---|---|---|---|
| `{{machine-1}}` | `{{Windows / macOS / Linux}}` | `{{Relative or approved base folder}}` | `{{Local clone root outside cloud sync}}` | `{{For example: keep outside OneDrive to avoid .git/index.lock}}` |
| `{{machine-2}}` | `{{Windows / macOS / Linux}}` | `{{Relative or approved base folder}}` | `{{Local clone root outside cloud sync}}` | `{{Optional second machine notes}}` |

## Rules for Registry Updates

1. Propose registry schema or location changes to the registry owner before editing.
2. Keep machine-specific paths absent until verified on that machine; treat absent paths as unknown.
3. Keep restricted internal paths and private client names out of public repositories.
