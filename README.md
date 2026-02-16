# Generative AI — Assignment #01

A collection of three deep-learning projects exploring sequence-to-sequence translation, denoising autoencoders, and variational autoencoders.

| # | Topic | Dataset | Key Technique |
|---|-------|---------|---------------|
| **Q1** | [Neural Machine Translation](Q1-Neural-Machine-Translation/) | English–Urdu parallel corpus | Vanilla RNN Seq2Seq |
| **Q2** | [Denoising Autoencoder](Q2-Denoising-Autoencoder/) | *(see notebook)* | Convolutional Autoencoder |
| **Q3** | [Variational Autoencoder](Q3-Variational-Autoencoder/) | Fashion-MNIST | VAE with latent-dim study |

---

## Repository Structure

```
Assignment#01/
├── README.md                        ← you are here
├── .gitignore
│
├── Q1-Neural-Machine-Translation/
│   ├── README.md
│   ├── notebook.ipynb               ← full experiment notebook
│   ├── report.tex                   ← LNCS LaTeX report source
│   ├── references.bib
│   ├── Q1_Report.pdf                ← compiled report
│   ├── figures/                     ← plots used in the report
│   └── models/                      ← saved model checkpoints
│
├── Q2-Denoising-Autoencoder/
│   ├── README.md
│   ├── notebook.ipynb               ← full experiment notebook
│   ├── Q2_Report.pdf                ← compiled report
│   └── prompts.txt
│
└── Q3-Variational-Autoencoder/
    ├── README.md
    ├── notebook.ipynb               ← full experiment notebook  (run on Kaggle GPU)
    ├── report.tex                   ← LNCS LaTeX report source
    ├── references.bib
    └── figures/                     ← save notebook plots here after execution
```

## How to Reproduce

1. **Clone** the repository.
2. Open the desired `notebook.ipynb` in **Kaggle** (GPU recommended) or Jupyter.
3. **Run All** cells — each notebook is self-contained and downloads its own data.
4. Figures are saved / displayed inline; copy them to the `figures/` folder if you want to compile the LaTeX report.

## Requirements

- Python ≥ 3.9
- PyTorch ≥ 1.12
- torchvision, matplotlib, seaborn, pandas, scikit-learn, numpy

> All dependencies are pre-installed on Kaggle.

## Author

**Muhammad Tahir**  
Generative AI Course — Spring 2026

## License

This repository is for educational purposes only.
