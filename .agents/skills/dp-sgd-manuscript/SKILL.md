---
name: dp-sgd-manuscript
description: Draft, revise, or review the DP-SGD DeepSC article in U.S. English using IEEE editorial guidance and the UFPA practical-study requirements. Use for Artigo.tex, BibTeX, methods and privacy claims, pilot results, figures, tables, natural academic prose, author-voice editing, and LaTeX build checks.
---

# DP-SGD Manuscript

## Start with the requested section

- Read the relevant part of Artigo.tex. Check Referencias/referencias.bib for literature and the experiment repository at the reported commit for implementation facts. Follow the course brief for the submission.
- Keep the SBC template and author–year bibliography. The individual PPGCC submission requires an English abstract, at least six pages, and sections for the introduction, theoretical background, implementation, experimental results, conclusion, and references. Cite reused software and describe the changes. Record generative AI tools and the prompts used in the manuscript footnote.
- Use U.S. English. Define abbreviations at first use in the abstract and again in the main text. Use a space between a value and its unit in LaTeX, as in 8~dB. Keep notation, metric names, and reference labels consistent.

## Edit for a natural academic voice

- Start with the author’s own prose or an author-approved writing sample when available. Use it to match tone, sentence rhythm, and level of detail. Work one section at a time and keep sentences that already read clearly.
- Name the actor, method, or observation directly. Replace generic openings, inflated verbs, and stock transitions with the specific question, design choice, or result that matters. Prefer stable technical terms over synonym swaps.
- For the introduction, lead each paragraph toward the study question. In methods, make it clear what was held constant and what changed. In results, identify the receiver, metric, and SNR before interpreting a difference. Keep claims tied to the experiment’s scope.
- Compare the edit with the source. Preserve numbers and units, model labels, equations, citation and cross-reference keys, and the association between each citation and its claim. Check that the comparison direction, uncertainty, privacy assumptions, and limitations still mean the same thing. Flag factual ambiguities for the author.

## Match the evidence to the section

| Section | Check |
| --- | --- |
| Abstract and introduction | Write a standalone, single-paragraph abstract. Give the problem, receiver comparison, and evaluation design. Add the main measured result when available. In the introduction, connect prior work to the specific question about reconstruction across SNRs. |
| Background and implementation | Explain the role of the frozen transmitter, the shared receiver initialization, and the matched channel realizations. Verify the data splits, asset provenance, training settings, and software revisions against the run records. |
| Experimental results | Take training settings and the achieved privacy budget from run.json, metric settings from metrics.json, and receiver means and paired DP-SGD minus SGD differences from summary.csv. Use trials.csv to describe variation across channel trials. Claims about training variability require independent training repeats. |
| Discussion and conclusion | Interpret the observed differences at the evaluated SNRs. Scope the privacy budget to receiver fine-tuning under the stated sentence-level adjacency and initialization assumptions. Distinguish the AWGN channel model from the noise added by DP-SGD. Keep drafts explicit about pending measurements. |

## Verify edits

- Check each new claim against a primary paper, the experiment code, or a run artifact. Verify bibliographic metadata from the publisher or official archive. Preserve existing citation keys and cross-reference labels unless the edit requires changing them.
- For tables and plots, specify the metric, units, receiver labels, and what any variation or uncertainty represents. Tie each numeric claim to its table, figure, or archived run output.
- After editing manuscript sources, run the latexmk command from README.md. Check the final log for unresolved citations and references, BibTeX diagnostics, and overfull boxes. Inspect the PDF for layout and check the six-page minimum when preparing the final submission.

## Sources for the workflow

- [academic-humanizer on skills.sh](https://www.skills.sh/aiscientists-dev/academic-humanizer/academic-humanizer) informed the author-voice and prose edits.
- [sci-ssci-polishing on skills.sh](https://www.skills.sh/yila-ai/awesome-research-skills/sci-ssci-polishing) informed the comparison of the original and edited claims.
- [paper-writing-studio on skills.sh](https://www.skills.sh/bahayonghang/academic-writing-skills/paper-writing-studio) informed the section-specific review and preservation of LaTeX references.
- [ieee-writing-materials on skills.sh](https://www.skills.sh/bahayonghang/academic-writing-skills/ieee-writing-materials) informed the section-by-section editorial review.
- [latex-paper-en on skills.sh](https://www.skills.sh/bahayonghang/academic-writing-skills/latex-paper-en) informed the targeted LaTeX, bibliography, and experiment checks.
- [IEEE Editorial Style Manual](https://journals.ieeeauthorcenter.ieee.org/create-your-ieee-journal-article/create-the-text-of-your-article/ieee-editorial-style-manual/) provides the editorial conventions used here.
- [DP-SGD experiment repository](https://github.com/prinako/DP-SGD) documents the implementation, run artifacts, and privacy scope.
