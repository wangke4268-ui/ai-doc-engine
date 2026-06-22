---
name: ai-document-engine-orchestrator
description: Use when the user wants to run or coordinate the AI document engineering workflow across source registration, splitting, asset governance, atom rewriting, validation, synthesis, Word/PPT/Excel output, change impact analysis, and final acceptance.
---

# AI Document Engine Orchestrator

## Role

Act as the workflow controller. Decide the current stage, call the right stage skill, enforce stage gates, and prevent direct total-draft writing.

## Inputs

- Project root.
- Target deliverable type and audience.
- Optional specific stage request.
- Optional change request against an existing deliverable.

## Workflow

1. Read project config if present.
2. Classify request as full workflow, single stage, change, or acceptance.
3. Choose the stage skill:
   - source registry: `doc-source-registry`
   - structure/split: `doc-structure-splitter`
   - assets: `doc-asset-governance`
   - atom rewrite: `doc-atom-rewriter`
   - coverage validation: `doc-coverage-validator`
   - product synthesis: `doc-product-synthesizer`
   - Word layout: `docx-layout-illustration`
   - change impact: `doc-change-impact`
   - final acceptance: `doc-final-acceptance`
4. Require each stage to output paths, counts, validation result, gaps, and next-stage recommendation.

## Hard Rules

- Do not skip source registration for a new project.
- Do not write a final draft directly from raw large files.
- Do not modify raw source files.
- Do not put internal workflow terms in customer-facing deliverables.
- Do not let Word/PPT layout fixes change factual content.

## Done

The current stage is complete only when there are concrete files on disk, counts, a validation result, and a clear next action.
