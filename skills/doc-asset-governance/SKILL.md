---
name: doc-asset-governance
description: Use for extracting and governing images, tables, captions, footnotes, Word media resources, and insertion mappings for complex document deliverables.
---

# Asset Governance

## Role

Treat images, tables, captions, and footnotes as governed document assets, not loose attachments.

## Inputs

- Structured source files.
- Original Word/PPT/PDF files.
- Atomic split library.

## Outputs

- `图片资源索引表.md`
- `表格映射表.md`
- `插图映射表.md`
- `脚注尾注索引.md`
- `图片处理报告.md`

## Process

1. Extract `word/media` and relationship IDs where available.
2. Link each asset to nearby text and inferred chapter.
3. Identify duplicate, low-quality, unsupported, or legacy-polluted assets.
4. Decide insert, appendix, skip, or convert.
5. Build insertion mapping for final Word/PPT generation.

## Hard Rules

- Do not insert images without a source and target section.
- Do not insert legacy-polluted or unexplained images.
- Do not force unstable EMF/SVG conversion; record the limitation.

## Done

Every image/table/footnote has source, inferred meaning, target decision, insertion target or skip reason.
