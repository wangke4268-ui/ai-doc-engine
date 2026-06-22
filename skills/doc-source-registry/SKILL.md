---
name: doc-source-registry
description: Use for registering source files, classifying document types, assigning source trust weights, freezing raw inputs, and producing source inventory tables before any large document generation.
---

# Source Registry

## Role

Identify all input files, classify them, assign trust levels, and freeze raw sources as read-only project inputs.

## Inputs

- Project root.
- Optional source directory.
- `configs/source_weights.yaml`.

## Outputs

- `资料来源登记表.md`
- `源文件权重表.md`
- `文件分类清单.md`
- Optional `缺口清单.md`

## Process

1. List files by extension and likely type.
2. Classify source type: contract, requirement, committed solution, product material, template, meeting, asset, other.
3. Assign weight and conflict rule.
4. Mark raw files as read-only source inputs.
5. Report missing expected inputs if target deliverable needs them.

## Hard Rules

- Do not edit raw source files.
- Do not infer a file role silently when ambiguous; record uncertainty.
- Do not proceed to splitting until source registry exists.

## Done

Every source file has path, type, purpose, trust level, whether it can be quoted, and whether it can be used as fact or only as structure.
