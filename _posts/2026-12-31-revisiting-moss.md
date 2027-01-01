---
title: "Revisiting MOSS"
subtitle: "Which genes vary together, in which patients, and how much of that do I believe?"
date: 2026-12-31
lane: methods
description: "What I fixed in MuMOSS and what happened when I shuffled the data from 1,156 tumors."
---

In 2022, my colleagues and I [published MOSS](https://doi.org/10.1093/bioinformatics/btac179), an R package for integrating multi-omic data. One of the questions that got me interested in developing it was pretty simple. What if a group of genes varies together beautifully in a small subset of patients, but I can barely see the pattern when I look at the entire cohort?

I wanted the method to help me find both the genes and the patients. After all, if I already knew which patients to look at, I could have saved myself quite a bit of work.

A few years and several datasets later, I had a much better idea of what I’d taken for granted when I wrote the original code. For one thing, I’d assumed it would be fairly obvious which samples to pair across assays. I’d also left myself with an awkward question whenever MOSS handed me a list of genes and patients. How much of that list would I get back if I ran the analysis again on slightly different data?

Those are the two reasons I went back to MOSS and wrote [MuMOSS](https://github.com/agugonrey/mumoss), its Python counterpart.

## A name for what I was already doing

Reading [Busygin, Prokopyev and Pardalos](https://doi.org/10.1016/j.cor.2007.01.005), particularly their discussion of singular value decomposition in Section 4, encouraged me to make that idea explicit in [MuMOSS](https://github.com/agugonrey/mumoss). There’s a nice precedent for [biclustering with sparse SVD](https://doi.org/10.1111/j.1541-0420.2010.01392.x).

The [original R package](https://github.com/agugonrey/MOSS) already let me set weights to zero on both sides of the expression matrix. Say one component keeps 60 patients and 50 genes. Put those rows and columns together on a heatmap and you get a 60 × 50 rectangle. That’s the bicluster. Other modules can share some of those genes or patients.

## A few things I had to fix

I’d left too much bookkeeping to whoever was using MOSS. Say I have one genotype per donor and RNA measurements from three visits. I can repeat the genotype three times and get two matrices with the same number of rows. I still have one donor.

I built the Python version around [MuData](https://doi.org/10.1186/s13059-021-02577-8) so I could keep the sample and feature IDs with each assay and [align the observations](https://github.com/agugonrey/mumoss/blob/9ddcd8b26e7892cce5f91695a156600096723296/src/mumoss/data/align.py) before fitting. When I set donors aside for validation, all their visits need to go with them.

I also found a bug. The code sorted singular values from an intermediate calculation, so the third number on the list could describe the wrong module. I fixed that in [sparse PCA](https://github.com/agugonrey/mumoss/commit/e5631cd1a717265afeec0a1265c480087df7788b) and [sparse PLS](https://github.com/agugonrey/mumoss/commit/0287b1b43b8f20f7d8fe47bc0537077108612553), and made the scales and signs consistent. The same genes and patients stayed in each module. Now each module carries its own measure of strength.

## How much do I trust a module?

In the [TCGA expression example](https://github.com/agugonrey/mumoss/blob/9ddcd8b26e7892cce5f91695a156600096723296/examples/spca_walkthrough_3_significance.ipynb), I took 1,156 tumors and 10,000 genes and shuffled the patients independently for each gene. That kept every gene’s distribution intact, right down to the outliers, while scrambling which measurements belonged to the same tumor.

I asked for 20 modules. The first had 60 genes, the second 130, the third 124. I could have run an enrichment analysis on any of those lists and spent a perfectly good afternoon explaining it.

So I repeated the experiment 1,000 times. After each shuffle, I refit the sparse model and kept the strongest of the 20 modules. That gave me something to compare each of the original modules against.

Every one of the 20 original modules beat every shuffled maximum. All 20 got the same [minimum attainable p-value](https://pubmed.ncbi.nlm.nih.gov/21044043/), about 0.001. So much for using that number to decide which module to look at first.

[Sill and colleagues](https://doi.org/10.1093/bioinformatics/btr322) had already brought stability selection to sparse SVD. I wanted to try a slightly different experiment. Keep the patients, move 10% of the entries around, and fit the model again. Then try 20%, 33% and 50%. How much of the original gene pattern comes back?

Four of those 20 modules scored below 0.5 on my [stability measure](https://github.com/agugonrey/mumoss/blob/9ddcd8b26e7892cce5f91695a156600096723296/src/mumoss/statistics/stability.py). I use it as an exploratory check. It summarizes how similar the gene weights remain as I disturb the data. I still have to check which patients come back, and whether the pattern holds in patients I left out.

## The one I’d still follow up

Module 20 was fragile. I had trouble recovering it as a separate module. But its genes were neighbors on chromosome 1, and their expression tracked DNA copy number in the same tumors.

Meanwhile, two modules that passed the statistical checks were strongly associated with the hospital that supplied the samples.

I’d still follow up on chromosome 1. I’d also want to know what differed between hospitals. And I’m glad I shuffled the data before spending that afternoon on enrichment analysis.

---

*Data and code.* These examples come from the [MuMOSS walkthroughs](https://github.com/agugonrey/mumoss/tree/9ddcd8b26e7892cce5f91695a156600096723296/examples) using our [TCGA pan-cancer dataset](https://doi.org/10.17632/r8p67nfjc8.1) (CC BY 4.0). We [adjusted the data across the cohort](https://doi.org/10.1038/s41598-020-65119-5), so checking patients left out of the fit tells us about reproducibility within this cohort. The permutation results depend on the shuffle being appropriate for the study design.
