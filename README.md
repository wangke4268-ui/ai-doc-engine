# AI Document Engine (AI 文档工程逻辑引擎)

10-stage gate-controlled pipeline + deai writing engine — Claude Code skills for Chinese long document processing and de-AI rewriting.

## What's Inside

| Module | Skills | Purpose |
|---|---|---|
| **Doc Engine** | 10 (1 orchestrator + 9 stages) | Long document pipeline — split, rewrite, validate, synthesize, layout |
| **deai** | 1 (42 files) | Dual-fingerprint de-AI writing engine — diagnose, classify, clear, inject, self-check |

## Doc Engine Pipeline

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

---

## deai — 去AI味写作引擎

Dual-fingerprint self-evolving writing engine. Converts "packaged cognition" into "exploratory cognition."

### Pipeline

```
Input → Diagnose → Classify (scene/length/type) → Load fingerprints
  → Clear AI fingerprints (P-series packaging + F-series inertia)
  → Inject human fingerprints (H-series exploratory + true-human)
  → Scene/length templates → Type rules → Self-check → Output
```

### Fingerprint Library

| Category | Files | Count |
|---|---|---|
| AI inertia (`fingerprints/ai/inertia.md`) | F-L01, F-R01~F-R04 — dash abuse, parallelism, "不是…而是" | 8 |
| AI deep-gen (`fingerprints/ai/deep_gen.md`) | F-S06, F-S07, F-C06 — uniform density, perfect tracking | 3 |
| Packaging (`fingerprints/ai/packaging.md`) | P-S01~P-L03 — preview frames, CODA endings, keyword bold | 8 |
| Human exploratory (`fingerprints/human/exploratory.md`) | H-C01~H-L04 — thought arrows, self-correction, non-closure | 14 |
| True human (`fingerprints/human/true_human.md`) | H-L02, H-L05, H-E02, H-E04, H-S06 — idioms, temper, quirks | 5 |
| Daodejing (`fingerprints/human/daodejing.md`) | H-C07~H-L06 — philosophical mode | 5 |
| Narrative (`fingerprints/human/narrative.md`) | H-C10~H-L12 + Short-H — story as argument | 12 |
| Essay (`fingerprints/human/essay.md`) | H-C13~H-L11 — argumentative non-fiction | 8 |
| Work document (`fingerprints/human/work_document.md`) | WD-F01~H06 — formal document mode | 14 |

### Evolution Engine

Self-improves via: ingest samples → dual-track extract → cross-verify → compress rules → update libraries. User feedback has highest weight — manual edits reverse-infer intent.

### Usage

```text
/deai

这段文字AI味太重，帮我改一下：
[ paste text ]
```

---

## License

MIT
