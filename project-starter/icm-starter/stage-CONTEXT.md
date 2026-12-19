---
type: reference
title: Stage Contract - {{NN}}_{{stage-name}}
version: 1.0.0
status: draft
tags:
  - icm
  - stage-contract
updated: "{{YYYY-MM-DD}}"
---

# {{NN}}_{{stage-name}} - {{job in five words}}

One job: {{The single transformation this stage performs.}}
Traceability: {{T-N}} (Parent: {{S-N}} -> {{O-N}} -> G-1)

## Inputs

- Working (this run): `../{{prev-stage-folder}}/output/{{input-file}}.md`
- Reference (every run): `../../_shared/{{rules-file}}.md`
- Reference (every run): `references/{{stage-guide}}.md`

Do NOT load: other stages' references, prior runs, or the full `_shared/` folder.

## Process

1. If any input is missing or empty, stop and report the exact missing path.
2. Perform the transformation using only the listed inputs and references.
3. Keep total loaded context under ~8,000 tokens.

## Outputs

- `{{output-file}}.md` -> `output/`

## Check

{{Copy the exact Verification Plan check from `../../GOST_PLAN.md`: who or what checks (human review, script command, or small model writing `check.md` with first line `pass` or `fail: <why>`). Edit output in place; the next stage reads whatever is here.}}
