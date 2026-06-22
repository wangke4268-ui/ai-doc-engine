---
name: docx-layout-illustration
description: Use for converting reviewed Markdown into Word DOCX with formal Chinese layout, readable tables, inserted images, captions, footnotes, headers, footers, and render/structural validation.
---

# DOCX Layout and Illustration

## Role

Generate polished Word deliverables from reviewed content and governed assets.

## Inputs

- Reviewed Markdown deliverable.
- Image insertion mapping.
- Table mapping.
- DOCX layout config.
- Asset directory.

## Outputs

- Formal `.docx` deliverable.
- `Word排版报告.md`
- `图片插入报告.md`

## Process

1. Apply configured page, font, heading, table, caption, header, and footer styles.
2. Convert Markdown headings, paragraphs, tables, lists, captions, and notes.
3. Insert images according to mapping with figure numbers and captions.
4. Normalize table widths, padding, repeated headers, and wrapping.
5. Run render QA when LibreOffice/soffice is available; otherwise run structural DOCX checks and report render limitation.

## Hard Rules

- Do not change factual content during layout.
- Do not insert images without mapping.
- Do not ship Word without structural or render validation.
- Do not put engineering process notes in the document body.

## Done

DOCX exists, image/table counts are checked, forbidden terms are absent, and the layout report states render or structural QA status.
