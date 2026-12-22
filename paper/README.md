# Paper source

**Looking for the paper? Open [Solar-Flare-Forecaster-Paper.pdf](../Solar-Flare-Forecaster-Paper.pdf).**

This folder only holds the files the PDF is built from:

| Path | What it is |
|---|---|
| `main.tex`, `sections/` | the text |
| `figures/`, `generated/` | figures, numbers and tables written by the code |
| `logos/` | the ORCID logo |
| `references.bib`, `references_check.md` | the references and how each was checked |
| `preprint.sty`, `arxiv.sty` | the page style |

To rebuild, run `latexmk -pdf main.tex` here and copy `main.pdf` over `../Solar-Flare-Forecaster-Paper.pdf`.
