---
title: "Revisiting MOSS"
subtitle: "What I learned about multi-omic integration, module stability and statistical inference after publishing the original method."
date: 2026-12-31
lane: methods
description: "How I use MuMOSS to check whether sparse multi-omic modules survive perturbation, exceed chance and recur in other patients."
---

I took an expression matrix with 1,156 patients and 10,000 genes and shuffled the patients independently for each gene. Every gene kept its original values. What I scrambled was which measurements belonged to the same tumor.

Then I asked for 20 sparse components.

I got 20.

The first one had 60 genes. The second had 130. The third had 124. I could have taken any one of those lists, run an enrichment analysis and spent the afternoon trying to explain it.

That little experiment in the [TCGA walkthrough](https://github.com/agugonrey/mumoss/blob/9ddcd8b26e7892cce5f91695a156600096723296/examples/spca_walkthrough_3_significance.ipynb) captures why I went back to a method my colleagues and I published in 2022. MOSS was doing exactly what I asked. I needed a better way to decide what to believe.

## What MOSS was already doing

The idea behind [MOSS](https://doi.org/10.1093/bioinformatics/btac179) was to find molecular patterns that might be particularly pronounced in a subset of patients. A gene signature that describes 60 tumors beautifully can get lost when I try to explain all 1,156 at once.

Reading [Busygin, Prokopyev and Pardalos (2008)](https://doi.org/10.1016/j.cor.2007.01.005), particularly Section 4 of their review, encouraged me to make the biclustering interpretation explicit in MuMOSS. I had been asking a biclustering question all along. Which genes vary together, and in which patients do I see that pattern? [Lee and colleagues (2010)](https://doi.org/10.1111/j.1541-0420.2010.01392.x) give a direct precedent for using sparse singular value decomposition to answer it.

For a matrix $X$ with patients in rows and genes in columns, one component contributes a pattern of the form

$$
d u v^\top.
$$

The entries of $u$ tell me which patients contribute and in which direction. The entries of $v$ do the same for genes. The scalar $d$ measures the strength of that component. By allowing zeros on both sides, I can pull out a group of patients and a group of genes together. I call that a module.

To see the bicluster, imagine that only 60 entries of $u$ and 50 entries of $v$ are nonzero. The contribution of this component is confined to the 60 × 50 rectangle where those patients and genes intersect. The original expression values outside that rectangle can be large. Other components can involve some of the same patients or genes.

In sparse PLS the two sides have a different meaning. I might have copy number on one side and expression on the other. Both sets of weights now refer to features, and each patient gets two scores. The biological question becomes whether tumors with a particular pattern of DNA gains and losses also share a pattern of expression.

The [original R package](https://github.com/agugonrey/MOSS) already had elastic net penalties on both sides and a rule for choosing sparsity. I kept those ideas in [mumoss](https://github.com/agugonrey/mumoss), a Python implementation built around MuData. What changed most was the work before and after the decomposition.

## Before fitting, what exactly is a row?

Consider a donor with a genotype measured once and RNA measured at three visits. I can repeat the genotype three times to pair it with the RNA. The resulting matrices have the same number of rows. I still have one donor.

With a list of matrices, I had left the analyst responsible for keeping track of those decisions. In mumoss, each assay retains its own identifiers. The [alignment code](https://github.com/agugonrey/mumoss/blob/9ddcd8b26e7892cce5f91695a156600096723296/src/mumoss/data/align.py) resolves the observations into a shared order before fitting. I can trace a selected feature back to its assay and a selected observation back to its sample.

That matters again during validation. If I put two visits in discovery and the third in validation, I have already seen that person's genotype. For a claim about new donors, I need to split by donor.

## What I had to fix before comparing modules

Suppose I sort the component strengths from largest to smallest but leave the gene lists in their original order. Can I still say that the third number measures the strength of the third gene list? I found a version of that problem in the code. The sorted singular values of an intermediate matrix could lose their correspondence with the sparse components I was reporting.

I changed the [sparse PCA output](https://github.com/agugonrey/mumoss/commit/e5631cd1a717265afeec0a1265c480087df7788b) and the [sparse PLS output](https://github.com/agugonrey/mumoss/commit/0287b1b43b8f20f7d8fe47bc0537077108612553) so each module carries its own strength. I also standardized the lengths and relative signs of the paired vectors. Those fixes left the selected members unchanged. They changed what I could reliably say about the members I had selected.

## After fitting, which module did I actually test?

An early version of mumoss attached significance results from the dense decomposition to the sparse component with the same number. That was convenient. It also assumed that component 8 was still component 8 after I removed most of its genes and patients.

Sparsity can change the pattern and its position in the list. I deprecated that check. The current [stability code](https://github.com/agugonrey/mumoss/blob/9ddcd8b26e7892cce5f91695a156600096723296/src/mumoss/statistics/stability.py) refits the sparse model at the original settings and asks three separate questions.

### 1. How much can I disturb the data before the module falls apart?

[Sill and colleagues (2011)](https://doi.org/10.1093/bioinformatics/btr322) incorporated stability selection into sparse SVD biclustering. Their work gives me a useful comparison. Resampling patients changes who is in the study. I also wanted to know what would happen if I kept the patients and disturbed some of their measurements.

My starting idea was to number every cell in the matrix, sample a fraction of those positions without replacement and move the values around. In the implementation, each selected cell takes the value of the next one, and the last takes the first. For example, four selected entries holding `[7, 5, 10, 4]` become `[5, 10, 4, 7]`.

By default I do this to 10%, 20%, 33% and 50% of the entries, separately within each assay. I standardize again and refit 50 times at each level.

The tricky part is recognizing the module when it comes back. I compare feature loading vectors, allowing for a reversal of sign, and match the original and refitted modules one to one. That prevents two original modules from claiming the same match. The stability score summarizes the area under the mean similarity curve, scaled by the range of perturbations.

A stability of 0.8 does **not** mean the model recovered exactly the same genes in 80% of runs. It measures how closely the loading patterns resemble each other as I disturb the data. I can look separately at how often each gene or patient stays in the module.

There is a limitation here that matters for biclustering. In sparse PCA I match modules by their gene weights. A module can score highly even if different patients carry the signal after refitting. I can inspect how often individual patients return, but I still want to measure recovery of the whole patient–gene rectangle.

### 2. Could shuffled data produce a module this strong?

I originally thought of taking the perturbation all the way to 100% and counting how often the same module came back. There is a catch. Even if I select 50 genes from pure noise, I am unlikely to get those particular 50 genes twice.

So I kept resemblance under chance as a descriptive measure, `chance_similarity`. For the statistical test, I changed both what I shuffle and what I count.

| Analysis   | What I shuffle                             | What I preserve                                       |
| ---------- | ------------------------------------------ | ----------------------------------------------------- |
| Sparse PCA | Patients independently within each feature | Each feature's distribution, including extreme values |
| Sparse PLS | Whole patient rows in the response assay   | Relationships among features inside each assay        |

For each shuffle I fit the sparse model again and keep its **largest** singular value. If I searched through 20 modules in the observed data, I give chance 20 opportunities too.

The PCA shuffle draws on [permutation parallel analysis](https://doi.org/10.1207/s15327906mbr2704_2). Comparing each sparse module to the largest strength in a refit is a choice I need to evaluate separately. I use the [Monte Carlo correction described by Phipson and Smyth](https://pubmed.ncbi.nlm.nih.gov/21044043/).

For an observed module of strength $d_k$ and $B$ shuffles, the reported adjusted p-value is

$$
p_k = \frac{1 + \sum_{b=1}^{B} \mathbf{1}\!\left[\max_j d^{(b)}_j \geq d_k\right]}{B+1}.
$$

Here $b$ indexes shuffles and $j$ indexes the modules found in each shuffle. This gives me a benchmark for what the strongest module could look like under a complete null at fixed settings. It leaves a harder question open. When three real modules are present, how often do I mistakenly report a fourth? The answer may also depend on how I chose the settings and whether the study design allows me to shuffle patients freely.

In the expression walkthrough, **all 20 modules reached the same minimum adjusted p-value**, about 0.001 with 1,000 shuffles. Four had stability below 0.5. The p-values had run out of resolution just where I wanted to start making distinctions.

### 3. Does the pattern hold in patients I left out?

I can freeze the weights and apply them to another group of patients. In sparse PCA I ask how much those genes vary together along the original direction. In sparse PLS I ask whether the two patient scores remain correlated. Then I fit the model afresh in those patients and look for the closest module.

These checks can disagree. A gene signature can still describe variation in new tumors even when a fresh decomposition combines it with another pattern or splits it in two.

The [copy-number and expression walkthrough](https://github.com/agugonrey/mumoss/blob/9ddcd8b26e7892cce5f91695a156600096723296/examples/spls_walkthrough_3_significance.ipynb) illustrates why that distinction matters. In the first module, the average selection frequency on the copy-number side was about 89% **even after breaking the patient pairing**. Neighboring genes on chromosome 3q tend to be gained together. They can keep turning up together regardless of whose expression measurements I give the model.

I would be comfortable following up the region. I would be much more cautious about picking one gene in it and calling it the driver.

## What I still want to fix

I want to test whether the perturbation curve earns its place. I can plant known groups of patients and genes in simulated data, then compare the curve with a simpler check that repeatedly fits MOSS on half the patients. Does the curve tell me anything extra about which gene sets I will recover in an independently simulated cohort? For the original cohort I can also check patient membership directly against the planted groups. If the simpler check does just as well, I would use it.

I still choose the elastic net mixing parameter, and the automatic sparsity rule still depends on the candidate values I give it. In a future version, I'd like to compare settings on separate patient groups and see how often the choice changes when I optimize for patient score agreement versus recovery of the same genes.

I also want to keep the uncomfortable results visible. In the expression walkthrough, two modules passed the statistical checks yet showed a strong association with the hospital that supplied the samples. Another was fragile, but the genes clustered on chromosome 1 and tracked DNA copy number. Those are very different reasons to go back to the data.

When I see a convincing block of color on a heatmap now, my first move is to draw the same plot after shuffling. I know I'll get another gene list. I want to see what it takes to get one as convincing as the original.

---

*Code and data.* The examples above come from the saved outputs and interpretations in [mumoss at commit 9ddcd8b](https://github.com/agugonrey/mumoss/tree/9ddcd8b26e7892cce5f91695a156600096723296). The walkthroughs use [Multi-Omic Pan-Cancer data from TCGA, version 1](https://doi.org/10.17632/r8p67nfjc8.1), released under CC BY 4.0. The [original study](https://doi.org/10.1038/s41598-020-65119-5) describes the cohort-wide preprocessing. Holding patients out of module discovery gives a within-cohort check. External replication remains a separate question.

*Method references.* González-Reymúndez and colleagues, [MOSS](https://doi.org/10.1093/bioinformatics/btac179), *Bioinformatics* 38(10), 2956–2958 (2022). Bredikhin, Kats and Stegle, [MUON](https://doi.org/10.1186/s13059-021-02577-8), *Genome Biology* (2022).
