---
type: reference
title: GitHub Sync Guide for Multi-Machine Users
version: 1.0.0
status: active
tags:
  - github
  - git-sync
  - guide
  - multi-machine
  - privacy
updated: 2026-12-09
---

# GitHub Sync Guide for Multi-Machine Users

This guide explains how to keep your customized personal repository (for example, `agent-context-personal` or `agent-context-<org>`) in sync across three computers using Git and GitHub. Keep your customized personal repository **private** on GitHub.

---

## 1. Where to Clone Your Repository (Avoid Cloud-Synced Folders)

Never store an active Git repository inside **OneDrive**, **iCloud Drive**, **Google Drive**, or **Dropbox**.

### Why Cloud Sync Breaks `.git`

A `.git` folder holds thousands of tiny files that change rapidly during commits, pulls, and branch switches. Background sync apps hash, lock, and upload those files while Git writes to them. That race triggers `.git/index.lock` errors, duplicate conflicted copies inside `.git/`, and broken repository history.

### Recommended Clone Locations Across Three Machines

- **Work Windows PC (Windows 10 or 11):** Clone to `C:\Users\<username>\src\<repo>` or `C:\dev\<repo>`. Avoid `Documents` and `Desktop` if OneDrive Known Folder Move backs them up.
- **Home Windows PC (Windows 10 or 11):** Clone to `C:\Users\<username>\src\<repo>` or `C:\dev\<repo>`.
- **Home Mac (macOS):** Clone to `~/src/<repo>` or `~/dev/<repo>`. Avoid `~/Documents` and `~/Desktop` if iCloud Drive or OneDrive sync is enabled.
- **Line endings:** Keep [.gitattributes](../.gitattributes) in the repository root (`* text=auto eol=lf`) so Windows and macOS do not create fake Line Feed (LF) diffs.

---

## 2. How Teams Share a Repo vs. One Person on Three Machines

Teams share one repository by protecting the `main` branch, editing on short-lived feature branches, opening a GitHub Pull Request (PR) to review changes, and merging back to `main`. That same branch-and-PR habit is the safest way for one person to avoid overwrites across three computers.

| Practice | Team Workflow | Solo Three-Machine Workflow |
| :--- | :--- | :--- |
| **Default branch (`main`)** | Protected; no direct pushes | Protected by habit; merge via branch and PR |
| **Edits** | One feature branch per task | Short branch (`git switch -c <type>/<topic>`) per edit |
| **Review** | Teammate approves PR | Self-review PR diff on GitHub before merging |
| **Pull cadence** | Pull before every task | Manual preview-then-pull before editing on any machine |
| **Push policy** | Explicit push to branch | Explicit human approval before every commit and push |

### Why Manual Preview-Then-Pull Beats Auto-Sync Here

Read-only reference repositories (such as a shared skills library) work well with a scheduled daily `git pull --ff-only`. Your personal context repository is edited from multiple computers, so use manual preview-then-pull when starting work on another machine, and require explicit approval before every push.

---

## 3. Exact Preview Commands (Before Pulling or Pushing)

Always preview what will change in both directions before altering local files or pushing to GitHub.

### Preview Incoming Changes (On GitHub, Not on This Machine)

```bash
git fetch --prune
git log --oneline HEAD..@{u}
git diff --stat HEAD..@{u}
git diff HEAD..@{u}
```

- `git fetch --prune` downloads the latest GitHub metadata without touching your local files.
- `HEAD..@{u}` shows commits and exact line diffs waiting on GitHub.

### Preview Outgoing Changes (On This Machine, Not on GitHub)

```bash
git status
git diff
git diff --staged
git log --oneline @{u}..HEAD
git diff @{u}..HEAD
```

- `git status`, `git diff`, and `git diff --staged` show uncommitted local edits.
- `@{u}..HEAD` lists local commits not yet pushed to GitHub.

---

## 4. Conflicts: Prevention and the Agent Stop Rule

### How Conflicts Happen

A conflict happens when two machines change overlapping lines in the same file, or when one machine deletes a file another machine edited. Divergence also happens when Machine A pushes commits to `main` while Machine B holds unpushed commits on `main`.

### How to Prevent Conflicts

1. Enable fast-forward-only pulls on every machine so Git refuses surprise merges:
   ```bash
   git config --global pull.ff only
   ```
2. Always fetch and pull `main` before starting edits on another computer.
3. Make edits on a short-lived branch instead of directly on `main`.

### Conflict Stop Rule for AI Agents

If `git pull --ff-only` fails, or if a branch shows merge conflicts, **the agent must stop and ask you**.

- The agent must **never** discard your work (`git reset --hard`, `git restore .`, `git clean -fd`, or `git push --force`) without explicit approval.
- The agent must show `git status`, `git log --oneline --left-right --graph HEAD...@{u}`, and every conflicting file path.
- Wait for your decision before running `git stash`, `git rebase`, `git merge --abort`, or manual line-by-line conflict resolution.

---

## 5. Plain-Language Agent Runbooks

### Runbook A: "Update this machine from GitHub"

1. Run `git status` to confirm no uncommitted local edits exist.
2. If uncommitted changes exist, stop and ask how to handle them first.
3. Run `git fetch --prune` to check GitHub safely without changing local files.
4. Run `git log --oneline HEAD..@{u}` and `git diff --stat HEAD..@{u}` to preview incoming commits and changed files.
5. Show the preview in plain language and ask for confirmation.
6. After approval, run `git pull --ff-only` to apply the update cleanly.

### Runbook B: "Publish my changes to GitHub"

1. Run `git status` and `git diff` to inspect every local change.
2. Complete the Pre-Push Privacy and Secret Check below (confirm no `*.local.md` or secret files appear).
3. If you are on `main`, switch to a working branch: `git switch -c <type>/<short-topic>`.
4. Stage intended files (`git add <files>`) and inspect `git diff --staged`.
5. Ask for explicit approval, then commit (`git commit -m "<clear summary>"`).
6. Preview outgoing commits (`git log --oneline @{u}..HEAD` or `git log --oneline origin/main..HEAD`).
7. Push the branch (`git push -u origin <branch>`) and open a GitHub PR into `main`.

---

## 6. Pre-Push Privacy, `*.local.md`, and Secret Check

Git history is permanent, and personal private repositories do not include paid GitHub Secret Protection. Before every commit and push, verify every item below alongside the ignore rules in [.gitignore](../.gitignore):

- [ ] **Private repository confirmed:** `git remote -v` points to your intended private GitHub repository.
- [ ] **No `*.local.md` files staged:** Machine-specific overrides and sensitive third-party notes stay in `*.local.md` files ignored by [.gitignore](../.gitignore). Verify `git status` lists zero `*.local.md` files.
- [ ] **No secrets or credentials:** Zero `.env*` files, Application Programming Interface (API) keys, passwords, tokens, `*.key`, or `*.pem` files appear in `git diff --staged`.
- [ ] **No unintended personal data:** Public or shared starter files contain zero private emails, phone numbers, addresses, or client records.
- [ ] **Clean Operating System (OS) and line endings:** Zero `.DS_Store`, `Thumbs.db`, `desktop.ini`, or line-ending noise (guarded by [.gitignore](../.gitignore) and [.gitattributes](../.gitattributes)).
- [ ] **Exact diff match:** `git diff --staged` contains only the changes you intend to publish.
