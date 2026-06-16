# Domain profile — FILL THIS IN FIRST

> ⚠️ This is a template. Replace every [PLACEHOLDER] with your project's specifics
> before using the review pipeline, or run `/init-project` and let it fill this in
> by interview. The referee agents read this file to know what field they are
> working in; left as placeholders, their reviews will be generic.

This file tells every agent what field it is working in. Agents read it before
planning, writing, or reviewing.

## Field

[YOUR FIELD — e.g. "computational molecular biology, focus on X"]. Describe the
kind of work: sequence analysis, structure prediction, population/comparative
genomics, single-cell, variant calling, etc.

## Organism / system

[e.g. human, mouse, a non-model organism, a microbial community]. Note the
reference assembly and annotation you work against.

## Target journals (descending selectivity)

- Flagship: [e.g. Nature, Cell, Science] — require a new mechanism, not an
  incremental extension.
- Strong specialist: [e.g. Nature Communications, Genome Biology, MBE, NAR,
  Genome Research] — the realistic target for most solid analyses.
- Method/tool: [e.g. Bioinformatics, NAR Genomics and Bioinformatics].

The submission workflow reads `journal-profile.md` for venue-specific rules.

## Primary data sources (always record the version/release)

List every database/resource you draw on, and the field where its version lives:
- [e.g. Ensembl — assembly + release]
- [e.g. UniProt — release]
- [e.g. a TE / annotation / expression / structure resource — version]
- [...]

## Common methods in this domain (and their standard tools)

- [e.g. disorder prediction: which predictors, benchmarked how]
- [e.g. homology search, divergence estimation, differential expression, etc.]
- Multiple testing: state your field's default correction (e.g. Benjamini–Hochberg).
- Effect sizes: state the effect-size measure for your default tests.

## Analysis-design conventions

The credibility of a result in this field rests on (adapt as needed):
1. appropriate statistical test for the data type and dependence structure,
2. multiple-testing correction across the full family of comparisons,
3. effect sizes and confidence intervals, not p-values alone,
4. robustness across independent methods/tools,
5. controls that rule out technical confounds.

## Toolchain

- Languages: [e.g. R, Python].
- Environments: [e.g. conda/micromamba + renv], captured with lockfiles.
- Pipeline orchestration: [e.g. Snakemake / Nextflow] for multi-step analyses.
- Reports: [e.g. Quarto / R Markdown]. Manuscript: [e.g. LaTeX].

## Writing conventions

- Scientific writing in [language]; development may be in [language].
- Claims calibrated to the data: small effects reported as small even when p is tiny.
- Every numerical claim traces to a figure, table, or script.
