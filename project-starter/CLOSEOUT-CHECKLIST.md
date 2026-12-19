---
type: checklist
title: Build Closeout Checklist for {{Project Name}}
version: 1.0.0
status: draft
tags:
  - closeout
  - verification
  - aar
  - checklist
updated: "{{YYYY-MM-DD}}"
---

# Build Closeout Checklist for {{Project Name}}

> Guide: Run these seven steps in exact order before marking `STATE.md` as `done`. Record verification evidence in [./WORKHISTORYLOG.md](./WORKHISTORYLOG.md).

## Ordered Closeout Steps

- [ ] **1. Verify Objectives:** Confirm every Objective (`O-N`) in [./GOST_PLAN.md](./GOST_PLAN.md) passes with the concrete evidence defined in the Verification Plan.
- [ ] **2. Review Lessons Learned and Run After Action Review (AAR):** Review all `LL-NNN` rows in [./LESSONSLEARNED.md](./LESSONSLEARNED.md) and complete the Closeout AAR section.
- [ ] **3. Clean and Organize:** Move final verified deliverables (including final ICM stage output, if used) into `project/`. Keep working files in `_build/`. Ask explicit Human Authorizer permission before deleting any file.
- [ ] **4. Storage Advice:** Advise the owner on how to store `_build/` working files versus `project/` deliverables.
- [ ] **5. Public Repository Hygiene (If Public):** Create or update `.gitignore` to exclude secrets, `*.local.md`, private notes, `repos/`, and working files the owner does not want shared. Warn the owner that Git history is permanent.
- [ ] **6. Private or Local Repository Hygiene (If Private or Local):** Advise the owner on folder organization, cleanup, and backups outside cloud-sync `.git` lock folders.
- [ ] **7. Final Status and Git Gate:** Set [./STATE.md](./STATE.md) status to `done`, append final entries to [./WORKHISTORYLOG.md](./WORKHISTORYLOG.md) and [./DECISIONSLOG.md](./DECISIONSLOG.md), and ask explicit permission before any `git commit` or `git push`.
