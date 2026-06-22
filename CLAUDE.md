# CLAUDE.md — AI Document Engine

## Repository

11 Claude Code skills: 10-stage long-document pipeline + deai dual-fingerprint writing engine for Chinese formal documents.

## Structure

```
skills/                          # 11 Claude Code skills
  ai-document-engine-orchestrator/SKILL.md   # Stage 0: Workflow controller
  doc-source-registry/SKILL.md              # Stage 1: Source registration
  doc-structure-splitter/SKILL.md           # Stage 2: Structure splitting
  doc-asset-governance/SKILL.md             # Stage 3: Asset governance
  doc-atom-rewriter/SKILL.md                # Stage 4: Atom rewriting
  doc-coverage-validator/SKILL.md           # Stage 5: Coverage validation
  doc-product-synthesizer/SKILL.md           # Stage 6: Product synthesis
  docx-layout-illustration/SKILL.md          # Stage 7: DOCX layout
  doc-change-impact/SKILL.md                # Stage 8: Change impact
  doc-final-acceptance/SKILL.md             # Stage 9: Final acceptance
  deai/                                     # Dual-fingerprint de-AI writing engine
    SKILL.md, classifier.md, config.yaml,
    evolution_engine.md, output_rules.md,
    fingerprints/ (ai/ + human/, 12 files),
    rules/ (general + by-type/, 8 files),
    templates/ (scenes/ + lengths/, 8 files),
    samples/, analyses/
configs/                         # Template configs for projects
  document_rules.yaml            # Split/compress/deai/output rules
  source_weights.yaml            # Source file registry template
```

## Skill Installation

Copy skill directories into `~/.claude/skills/`. Claude Code auto-discovers them.

## No Build System

Pure markdown + yaml. No dependencies at the repo level. Each project using these skills brings its own runtime (Python 3.12+ with python-docx for .docx output).

## Avoid Creating

No .md files beyond what's required (README, CLAUDE.md, skill files).
