# AI Document Engine (AI 文档工程逻辑引擎)

10-stage gate-controlled pipeline for long document processing — designed for Chinese formal documents (bids, proposals, reports, technical specs).

## Overview

Turn raw large documents (100K+ words) into polished, traceable deliverables through a structured pipeline. Each stage is a Claude Code skill with strict input/output gates.

## Pipeline

```
Source Registry → Structure Split → Asset Governance → Atom Rewrite
    → Coverage Validate → Product Synthesize → DOCX Layout
    → Change Impact ↺   → Final Acceptance ✓
```

| # | Skill | Purpose |
|---|---|---|
| 0 | `ai-document-engine-orchestrator` | Workflow controller — decide stage, enforce gates |
| 1 | `doc-source-registry` | Register source files, assign trust weights |
| 2 | `doc-structure-splitter` | Split large files into atomic chunks (≤5000 chars) |
| 3 | `doc-asset-governance` | Govern images, tables, captions, footnotes |
| 4 | `doc-atom-rewriter` | Rewrite atoms — de-AI, compress, align with specs |
| 5 | `doc-coverage-validator` | Validate source coverage and consistency |
| 6 | `doc-product-synthesizer` | Assemble atoms into deliverable Markdown |
| 7 | `docx-layout-illustration` | Generate formal Word .docx with Chinese typesetting |
| 8 | `doc-change-impact` | Classify change requests, route to correct regression |
| 9 | `doc-final-acceptance` | Final delivery QA — format, content, compliance |

## Installation

Each skill is a self-contained directory. Install to your Claude Code skills:

```bash
# Copy all skills
cp -r skills/* ~/.claude/skills/

# Copy config templates (edit for your project)
cp -r configs/ YOUR_PROJECT/configs/
```

## Configuration

The pipeline expects two config files per project:

- `configs/source_weights.yaml` — source file registry with trust levels
- `configs/document_rules.yaml` — split/compress/deai/output rules

Templates are provided in `configs/`. Customize for your document type.

## Usage

Start a full pipeline run:

```text
/ai-document-engine-orchestrator

Run the full pipeline on my document. Project root is C:\my-project.
The source is a 200K-word bid proposal — target 60K words, formal .docx output.
```

Or jump to a specific stage:

```text
/doc-atom-rewriter

Rewrite atom A005_v1.md to formal deliverable content. Remove AI fingerprints,
compress per signal level B (40% retention), align with contract requirements.
```

## Core Invariants

- Never modify raw source files
- Never skip source registration for a new project
- Never fabricate data — mark uncertainty with `[待确认: ...]`
- Never put internal pipeline terms in customer deliverables
- Never allow 5000+ character blocks into the writing stage

## Example Project

```
project/
├── source/              # Raw source files (read-only)
├── configs/
│   ├── document_rules.yaml
│   └── source_weights.yaml
└── output/
    ├── 00_诊断报告/
    ├── 01_结构化中间稿/
    ├── 02_原子化拆分库/
    ├── 03_原子任务修订区/
    ├── 04_校验报告/
    ├── 05_成品草稿/
    └── 06_最终验收/
```

## License

MIT
