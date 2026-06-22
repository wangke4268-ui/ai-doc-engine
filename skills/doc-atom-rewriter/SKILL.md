---
name: doc-atom-rewriter
description: Use for revising atomic document chunks into deliverable-ready content while preserving source traceability, versioning, terminology consistency, and conflict rules.
---

# Atom Rewriter

## Role

Revise atom files into formal deliverable content without fabricating facts or breaking traceability.

## Inputs

- Atom file.
- Summary card.
- Source weights.
- Term map.
- Forbidden terms and legacy pollution terms.
- Relevant contract/requirement matrices.

## Outputs

- Versioned revised atom files.
- `冲突与纠偏记录.md`
- `待确认事项表.md`
- Updated coverage matrix entries.

## Process

1. Locate target deliverable chapter.
2. Clean internal process terms and bid-stage language.
3. Replace legacy project facts with current project facts only when source-backed.
4. Align with contract, requirements, and committed solution.
5. Mark uncertainty with configured placeholder.
6. Save as a new atom version.

## Hard Rules

- Do not overwrite older atom versions.
- Do not add unconfirmed technical indicators, dates, model numbers, sites, or names.
- Do not silently resolve source conflicts; record them.

## Done

The revised atom has a new version, clean formal language, traceable facts, and updated matrix status.
