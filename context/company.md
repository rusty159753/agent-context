---
type: reference
title: Organization Facts and Approved Claims
version: 1.0.0
status: active
tags:
  - organization
  - company
  - starter-template
updated: 2026-12-09
---

# Organization Facts and Approved Claims

> Guide: Store verified facts about one organization in this file. Treat any `{{...}}` placeholder as unknown, never as a fact. Delete `> Guide:` lines once you finish customizing this file.

## One Repository per Organization Rule

Keep **one repository per organization**. Do not store unrelated businesses inside this repository, and do not create a multi-organization `companies/` folder here. When you support a second organization, create a separate `agent-context-<organization>` repository for it. Keeping separate repositories prevents cross-business fact leaks when agents load context.

## Organization Profile

- **Legal or trading name:** `{{Organization name}}`
- **Primary domain or website:** `{{https://example.com}}`
- **Core offers (products or services):** `{{List current approved offers}}`
- **Target customers:** `{{Describe who the organization serves}}`
- **Customer problem solved:** `{{State the core problem solved}}`
- **Confirmed by and date:** `{{Owner name}}` on `{{YYYY-MM-DD}}`

## Approved Public Claims

Only repeat claims in this table when drafting customer-facing copy, proposals, or public docs. If a claim is not listed here, ask the owner before writing it.

| Claim ID | Approved Wording | Proof Source | Usage Limits | Confirmed Date |
|---|---|---|---|---|
| `CLM-001` | `{{Exact approved claim wording}}` | `{{Document, URL, or test record}}` | `{{Where or when this claim applies}}` | `{{YYYY-MM-DD}}` |

## Off-Limits and Unverified Topics

- Never invent pricing, delivery timelines, certifications, customer counts, or warranties.
- Never copy facts from one division or product line to another unless confirmed in writing.
- Keep confidential financial records, credentials, and personnel notes out of this file.
