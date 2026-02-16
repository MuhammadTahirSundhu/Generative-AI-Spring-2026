# Q3 — Variational Autoencoder (VAE) on Fashion-MNIST

A Variational Autoencoder for generative modeling of fashion images, with an experimental study across multiple latent dimensions.

## Overview

| Item | Detail |
|------|--------|
| **Architecture** | Fully-connected VAE with BatchNorm |
| **Dataset** | Fashion-MNIST (70,000 images, 10 classes) |
| **Latent Dims Studied** | 2, 5, 10, 20, 50 |
| **Loss** | BCE reconstruction + KL divergence |

## Files

| File | Description |
|------|-------------|
| `notebook.ipynb` | Complete experiment notebook (Kaggle-ready) |
| `report.tex` | LNCS-format technical report (LaTeX source) |
| `references.bib` | BibTeX references |
| `figures/` | Save notebook plot outputs here to compile the report |

## Quick Start

1. Open `notebook.ipynb` on **Kaggle** with **GPU accelerator**.
2. **Run All** — downloads Fashion-MNIST automatically.
3. After execution, save the output plots into `figures/` and compile `report.tex`.

## Notebook Sections

1. **Setup & Imports**
2. **Dataset Preparation** — load, split (54k/6k/10k), visualize
3. **VAE Architecture** — Encoder (512→256→d), Reparameterization Trick, Decoder (d→256→512→784)
4. **Loss Function** — BCE + KL divergence (math documented in markdown)
5. **Training & Validation** — 30 epochs, per-epoch tracking
6. **Training Curves** — total, reconstruction, KL loss plots
7. **Test Evaluation** — quantitative metrics
8. **Image Reconstruction** — original vs. reconstructed
9. **Image Generation** — random latent samples decoded
10. **t-SNE Latent Space** — 2D projection colored by class
11. **Latent Interpolation** — smooth transitions between classes
12. **Per-Class Reconstruction Loss** — bar chart by category
13. **Experimental Study** — train 5 models (d=2,5,10,20,50), comparison tables & charts, manifold traversal
14. **Summary**

## Key Figures

| Figure | Notebook Section |
|--------|-----------------|
| Class distribution bar chart | §2 |
| Training curves (3 panels) | §6 |
| Reconstruction grid | §8 |
| Generated samples grid | §9 |
| t-SNE latent space | §10 |
| Interpolation grid | §11 |
| Per-class loss bar chart | §12 |
| Latent-dim comparison table & bars | §13.1 |
| Reconstruction comparison across dims | §13.3 |
| Generation comparison across dims | §13.4 |
| 2D scatter + manifold traversal | §13.5–13.6 |
