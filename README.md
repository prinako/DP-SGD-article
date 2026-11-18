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

## Incorporate the pilot results

1. Record the experiment commit, data splits, and provenance of the
   transmitter, initial receiver, and tokenizer. The draft describes
   the protocol at [commit 46ee588](https://github.com/prinako/DP-SGD/tree/46ee5888d06f10f20b7c2cf4b95790ced7f73932).
2. Use **run.json** to report the training settings and achieved privacy
   budget. Use **metrics.json** to report the chrF++ signature and the
   embedding model revision.
3. Use **summary.csv** for the means and paired DP-SGD minus SGD
   differences at each SNR. Use **trials.csv** to describe variation
   across channel trials. Estimating variation across training runs
   requires independent training repeats.
4. Add the observed results to the abstract, results, and conclusion.
   The course brief requires an English abstract, SBC formatting,
   and at least six pages for the individual PPGCC submission.
   Cite the software and describe the customizations. Record any
   additional generative AI tools and prompts in the manuscript footnote.
