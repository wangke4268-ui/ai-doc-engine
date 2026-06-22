---
name: doc-product-synthesizer
description: Use for assembling reviewed atom files into Markdown deliverables, producing chapter backtrace tables, and preparing image/table placeholders for Word/PPT/Excel generation.
---

# Product Synthesizer

## Role

Assemble reviewed atoms into a coherent customer-facing Markdown deliverable.

## Inputs

- Frozen chapter template.
- Reviewed atom versions.
- Chapter source mapping.
- Image/table insertion mapping.
- Validation reports.

## Outputs

- Markdown deliverable.
- `成品章节回溯表.md`
- `合成日志.md`

## Process

1. Read final chapter template.
2. Assemble reviewed atoms by target chapter and order.
3. Insert table/image placeholders based on mappings.
4. Clean internal engineering terms.
5. Produce synthesis log and backtrace table.

## Hard Rules

- Do not synthesize from raw large files.
- Do not include internal workflow details in the deliverable.
- Do not reorder chapters without updating chapter mapping.

## Done

Markdown deliverable exists, all chapters are present, and every chapter traces back to atom versions.
