---
type: reference
title: Hardware and Local Environment Inventory (HARDWARE.md)
version: 1.0.0
status: draft
tags:
  - hardware
  - devices
  - operating-system
  - template
updated: 2026-12-09
---

# Hardware and Device Inventory

> Guide: Replace `{{...}}` placeholders with your real devices and delete `> Guide:` lines. Never record serial numbers, Internet Protocol (IP) addresses, or login passwords.

## 1. Work Machine(s)

| Alias | Device / Model | Operating System (OS) | CPU / RAM / Graphics | Default Shell | Local Context Path |
|---|---|---|---|---|---|
| `{{work-pc}}` | `{{Device or model}}` | `{{OS and version}}` | `{{CPU / RAM / GPU}}` | `{{PowerShell / zsh / bash}}` | `{{Path outside cloud sync}}` |

## 2. Home Machine(s)

| Alias | Device / Model | Operating System (OS) | CPU / RAM / Graphics | Default Shell | Local Context Path |
|---|---|---|---|---|---|
| `{{home-pc}}` | `{{Device or model}}` | `{{OS and version}}` | `{{CPU / RAM / GPU}}` | `{{PowerShell / zsh / bash}}` | `{{Path outside cloud sync}}` |

## 3. Mobile Devices

| Device | Operating System | Primary AI Use |
|---|---|---|
| `{{Phone model}}` | `{{iOS / Android}}` | `{{Voice notes, quick chat queries, calendar checks}}` |
| `{{Tablet model (optional)}}` | `{{iPadOS / Android}}` | `{{Document review, reading}}` |

## 4. Peripherals and Local Infrastructure

- **Monitors and dock:** `{{Example: Dual monitors via dock, or None}}`
- **Backup or local storage:** `{{Example: External drive or local backup}}`
- **Printers and scanners:** `{{Example: Office printer/scanner, or None}}`
- **Audio / dictation:** `{{Example: Desk microphone for voice-to-text, or Built-in}}`

## 5. OS and Cross-Machine Sync Notes

- **Cloud-sync `.git` warning:** Keep active Git repositories outside Windows OneDrive Known Folder Move (`Desktop`/`Documents`) and macOS iCloud Drive to avoid `.git/index.lock` errors and sync conflicts (see `docs/GITHUB-SYNC.md` in the starter repo).
- **Line endings:** Keep `./.gitattributes` (`* text=auto eol=lf`) in your repo root so Windows and macOS files stay consistent.

## 6. Installed Local AI Tools

| Tool | Installed On | Notes |
|---|---|---|
| Google Antigravity | `{{Machine aliases or Not installed}}` | Reads `AGENTS.md` natively |
| Cursor | `{{Machine aliases or Not installed}}` | Reads `AGENTS.md` natively |
| Claude Code | `{{Machine aliases or Not installed}}` | Reads [./CLAUDE.md](./CLAUDE.md) (`@AGENTS.md`); needs Git Bash on Windows |
| OpenAI Codex CLI | `{{Machine aliases or Not installed}}` | Reads `AGENTS.md` natively |
| Gemini CLI | `{{Machine aliases or Not installed}}` | Configure `context.fileName` in `~/.gemini/settings.json` |
| Local model runner (e.g., Ollama) | `{{Machine aliases or Not installed}}` | `{{Local models and RAM/VRAM limits}}` |
