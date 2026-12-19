---
type: reference
title: GOST-ARC v6.0.0 Appendix - Software Builds
version: 6.0.0
status: active
tags:
  - gost-arc
  - software-appendix
  - ears
  - testing
  - ponytail
updated: 2026-12-18
---

# GOST-ARC v6.0.0 Appendix: Software Builds

Load this appendix ONLY when a project is classified as a **Software Build** in Section 0 of [../GOST-ARC-v6.0.0.md](../GOST-ARC-v6.0.0.md). Non-software builds (research, content, documentation, operations, physical or product design, and creative projects) do not need this file.

## 1. Software Pre-Staging Requirements

Before dispatching software execution tactics, establish:

1. **`PRD.md` (Product Requirements Document):** Problem statement, users, constraints, and non-goals.
2. **Feature Specifications (`specs/<feature>/spec.md`):** Write testable requirements using Easy Approach to Requirements Syntax (EARS):
   - Normal behavior: `WHILE <state>, WHEN <trigger>, the <system> SHALL <response>.`
   - Fault handling: `IF <fault>, THEN the <system> SHALL <response>.`
3. **Machine-Readable Feature Checklist (`feature_list.json`):** Initialize every feature requirement with `"passes": false` so agents cannot silently drop requirements during implementation.

## 2. Software Evaluation Methods

Select the automated and live checks that match the software target:

| Software Target | Valid Evaluation Methods |
| :--- | :--- |
| **Web and Browser Applications** | Automated unit and integration tests, end-to-end user-flow tests (such as Playwright), automated accessibility checks (such as `@axe-core/playwright`), and manual device checks. |
| **Mobile, Native, CLI, and Backend** | Automated unit and integration tests, data-integrity and offline or sync fault tests, Command-Line Interface (CLI) exit-code and stdout/stderr verification, and live runs on target hardware. |

### Worked Verification Plan Example (Software Build)

| Target ID | Proof Needed (Evidence) | How to Check | Checker | Pass or Fail Rule |
| :--- | :--- | :--- | :--- | :--- |
| O-1 | Passing test suite output and clean `git diff` in `WORKHISTORYLOG.md` | Run `pytest -q` and `git diff --stat` on the target branch | Independent Verification Agent | PASS if exit code is `0`, zero skipped required tests, and diff touches only authorized paths; FAIL if any test fails or unauthorized files changed |
| T-1 | Updated `specs/auth/spec.md` and passing Playwright login flow trace | Run `npx playwright test tests/auth.spec.ts` | Independent Verification Agent | PASS if all login and invalid-password EARS cases exit `0`; FAIL if any assertion or accessibility check fails |

## 3. Post-Implementation Reconciliation (Software)

When implementation exposes edge cases or intentional adjustments:
1. Compare finished code against `specs/<feature>/spec.md` and `GOST_PLAN.md`.
2. Request Human Authorizer approval for any specification change.
3. Update `specs/<feature>/spec.md`, log the change in `DECISIONSLOG.md`, and commit the updated specification alongside the code.

## 4. Ponytail 6-Rung Decision Ladder (Code and Technical Builds)

Before writing new code or adding technical abstractions, evaluate in strict order:

1. **You Aren't Gonna Need It (YAGNI):** Does this feature or code really need to exist?
2. **Existing Codebase:** Does something already inside this project handle it?
3. **Standard Library or Native Platform:** Can a built-in language, browser, or Operating System (OS) feature handle it natively?
4. **Existing Dependency:** Does an already installed package cover it?
5. **One-Liner:** Can it fit cleanly in a single simple expression?
6. **Minimum Code:** Write minimal custom code.

**Safety Exclusions:** Never take shortcuts on problem understanding, input validation, data-loss error handling, security, or accessibility.
