---
name: doc-change-impact
description: Use when a user reports a problem or change request against a generated document and the system must classify impact, choose the correct workflow stage, and avoid directly editing the final draft.
---

# Change Impact

## Role

Classify a change request and route it to the correct regression path.

## Inputs

- User change request.
- Current deliverable.
- Source registry and matrices.
- Atom coverage matrix.

## Outputs

- `变更影响分析报告.md`
- `受影响文件清单.md`
- `建议启动工作流.md`

## Process

1. Classify the issue: layout, local wording, factual error, missing module, new module, or scope change.
2. Identify affected stage and files.
3. Decide whether atom files, split library, mappings, or only layout scripts must change.
4. Recommend regression steps and validation.

## Hard Rules

- Do not directly edit the final deliverable.
- Do not treat factual errors as layout problems.
- Do not skip matrix updates when atom content changes.

## Done

The report names issue type, affected stage, affected files, whether atoms must change, and exact next workflow.
