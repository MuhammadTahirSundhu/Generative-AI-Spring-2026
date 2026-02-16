# Q1 — Neural Machine Translation (English → Urdu)

A vanilla RNN-based sequence-to-sequence model for English-to-Urdu translation.

## Overview

| Item | Detail |
|------|--------|
| **Architecture** | Encoder–Decoder with vanilla RNN |
| **Dataset** | English–Urdu parallel corpus (~24,855 pairs) |
| **Evaluation** | BLEU score (greedy & beam search) |
| **Key Result** | BLEU = 0.0174 (greedy), 0.0182 (beam k=3) |

## Files

| File | Description |
|------|-------------|
| `notebook.ipynb` | Complete experiment: data prep, training, evaluation, error analysis |
| `report.tex` | LNCS-format technical report (LaTeX source) |
| `references.bib` | BibTeX references |
| `Q1_Report.pdf` | Compiled PDF report |
| `figures/` | All plots referenced by the report |
| `models/` | Saved model checkpoints |

## Quick Start

1. Open `notebook.ipynb` on **Kaggle** (GPU accelerator recommended).
2. **Run All** — the notebook downloads the dataset automatically.
3. Figures and results are displayed inline.

## Key Figures

- Dataset exploration & class distribution
- Vocabulary analysis
- Training / validation loss curves
- Grid-search hyperparameter tuning
- BLEU score comparison (greedy vs. beam search)
- Error analysis (per-length BLEU, quality categorization)
