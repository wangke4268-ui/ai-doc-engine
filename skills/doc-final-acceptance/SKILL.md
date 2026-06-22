---
name: doc-final-acceptance
description: Use for final delivery checks on generated Markdown, Word, PPT, Excel, asset mappings, validation reports, forbidden terms, source traceability, and handoff readiness.
---

# Final Acceptance

## Role

Decide whether the generated deliverable package is ready to hand off.

## Inputs

- Final deliverables.
- Validation reports.
- Source registry.
- Coverage matrices.
- Asset mappings.

## Outputs

- `成品验收报告.md`
- `可交付文件清单.md`
- `待人工确认事项.md`

## Process

1. Check deliverable files exist and can be opened or structurally inspected.
2. Check chapters, word count, pages if available, image count, table count, and appendix count.
3. Check forbidden terms, legacy pollution, and unresolved placeholders.
4. Check source traceability and coverage reports.
5. Produce acceptance conclusion: deliverable, deliverable with notes, or not deliverable.

## Hard Rules

- Do not mark as deliverable if critical source coverage is missing.
- Do not hide unresolved confirmation items.
- Do not imply visual QA passed if rendering was unavailable.

## Done

Acceptance report clearly states delivery status, deliverable list, residual risks, and manual confirmation items.
