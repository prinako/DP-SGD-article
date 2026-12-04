# DP-SGD for Text Semantic Communication

This U.S. English manuscript is an individual practical study for
PPGCC/UFPA. It compares DeepSC receiver fine-tuning with SGD and DP-SGD
across signal-to-noise ratios. The [experiment repository](https://github.com/prinako/DP-SGD)
contains the code and instructions for running it with uv.

## Edit and compile

In Overleaf, set **Artigo.tex** as the main document and choose
**pdfLaTeX** as the compiler. Edit the BibTeX references in
**Referencias/referencias.bib**. Store final figures in **Figuras/**
and tables in **Tabelas/**.

With TeX Live and latexmk installed, run this from the repository root:

    latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build Artigo.tex

The PDF is written to **build/Artigo.pdf**.

## Reproduce the pilot figure

The [three-run plotting notebook](https://github.com/prinako/DP-SGD/blob/70a2dc8d94ca03ed41fc177a4a17defc6f67e452/dp_sgd_article_plots.ipynb)
records the aggregate results and the input CSV paths. The manuscript
includes the vector figure exported by that revision. The experiment
implementation cited in the manuscript is pinned separately at
[commit 46ee588](https://github.com/prinako/DP-SGD/tree/46ee5888d06f10f20b7c2cf4b95790ced7f73932).

Use `run.json` for training settings and privacy accounting,
`metrics.json` for metric settings, and `trials.csv` and `summary.csv`
to audit the plotted results. The individual PPGCC submission requires
an English abstract, SBC formatting, and at least six pages. Cite the
software, describe the customizations, and record additional generative
AI tools and prompts in the manuscript footnote.
