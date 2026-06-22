---
name: doc-structure-splitter
description: Use for converting Word/PDF/Markdown/TXT sources into structured intermediate files, detecting large files, splitting them into atomic chunks, and generating summary cards.
---

# Structure Splitter

## Role

Turn large or complex source files into structured, traceable, atomic units that can be processed without context overflow.

## Inputs

- Registered source files.
- `configs/document_rules.yaml`.
- Source weights.

## Outputs

- Structured Markdown files.
- Atomic split directories.
- Summary card directories.
- `拆分校验报告.md`.

## Process

1. Detect large files by size, character count, heading count, and resource complexity.
2. Convert source to structured Markdown while preserving headings, tables, image placeholders, footnote placeholders, and source order.
3. Split by semantic boundaries first, character threshold second.
4. Generate one summary card per atom.
5. Validate no atom exceeds the configured threshold.

## Hard Rules

- Do not lose source order.
- Do not mix unrelated topics into one atom.
- Do not allow 5000+ character blocks into writing.
- Do not write final deliverables.

## Done

All large files have structured drafts, atom files, summary cards, and a split report with counts and max block length.
