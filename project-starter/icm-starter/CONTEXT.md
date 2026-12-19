---
type: reference
title: ICM Pipeline Context for {{Project Name}}
version: 1.0.0
status: draft
tags:
  - icm
  - context
  - pipeline
updated: "{{YYYY-MM-DD}}"
---

# {{Project Name}} Pipeline (`_build/CONTEXT.md`)

> Guide: Copy this file to `_build/CONTEXT.md` ONLY when using the Interpretable Context Methodology (ICM) build model. Delete `icm-starter/` if using the GOST-ARC Native model.

One-line purpose: {{What this sequential pipeline transforms from raw input to final deliverable in `project/`.}}

## Stage Sequence

| Stage Folder | Tactic ID | One Job | Check Type |
| :--- | :--- | :--- | :--- |
| `stages/01_{{stage-one}}/` | `T-1` | {{Job in five words}} | {{Human review / Script / Small model}} |
| `stages/02_{{stage-two}}/` | `T-2` | {{Job in five words}} | {{Human review / Script / Small model}} |

## Shared Factory References (`_build/_shared/`)

- `_shared/{{rules-or-voice}}.md`: {{Stable rules loaded by stages that cite it}}

## Status and Closeout Rules

1. Stage status lives on disk (`stages/NN_<stage>/output/` plus `check.md` or human sign-off). Mirror the active stage in root [../STATE.md](../STATE.md) without creating a second manual tracker.
2. Keep every stage context load under ~8,000 tokens.
3. At Build Closeout, move the verified final stage output into `../project/`.
