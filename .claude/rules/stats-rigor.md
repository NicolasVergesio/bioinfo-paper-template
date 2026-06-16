# Rule — statistical rigor

This is the standard the `stats-referee` enforces and that the `writer` and
`coder` must satisfy before any results-bearing commit. It applies to every
quantitative claim in the manuscript, figures, and supplementary material.

## Test selection

- State, for every comparison, which test was used and why it fits the data
  (distribution, paired vs unpaired, independence of observations).
- Watch for pseudoreplication: residue-level, isoform-level, gene-level, and
  protein-level observations are NOT interchangeable units. Declare the unit of
  analysis for each test and check it is not inflating n.
- Non-parametric (Mann–Whitney U / Wilcoxon) is fine, but report the matching
  effect size (rank-biserial r), not just the p-value.

## Multiple testing

- Identify the full family of comparisons and correct across it
  (Benjamini–Hochberg by default). Correcting within a panel but not across
  panels is a common and reviewable error.
- Report corrected p-values, and say which correction and which family.

## Effect sizes and uncertainty

- Every p-value is accompanied by an effect size and, where feasible, a
  confidence interval (bootstrap is acceptable).
- A statistically significant but negligible effect (e.g. r ≈ 0.01–0.05) must be
  described as negligible in the text and is a candidate for the supplement, not
  a headline result.

## Sample sizes

- Report n for every group in every comparison, at the unit of analysis.
- Flag any conclusion that rests on small n (rule of thumb: n < 20 per group, or
  any group dominating/driving an aggregate). Down-weight or add CIs.

## Tool- and method-dependence (the confound that sinks structural-bioinfo papers)

- A disorder/structure metric derived from a single predictor is suspect if that
  predictor's behaviour correlates with the very variable under study. The
  canonical case: 1−pLDDT (and anything AlphaFold-derived) degrades with shallow
  or low-quality MSAs, and MSA depth correlates with sequence novelty/age and
  repetitiveness. Any age-, novelty-, or repeat-related disorder claim built only
  on pLDDT must be reproduced with a sequence-only predictor (e.g. PUNCH2-light)
  before it can pass.
- More generally: if a result could be an artifact of the tool rather than the
  biology, require a second, methodologically independent line of evidence.

## Pre-specification

- The analysis plan (which tests, which corrections, which thresholds) is written
  before the comparisons are run, in the strategy phase, and any threshold
  (e.g. a disorder cutoff) is justified, not chosen post hoc.

## Evidence basis — verified vs inferred

You review code statically; you do not execute it. A bug you can only see by
reading the code is a hypothesis, not a fact, because the runtime behaviour may
differ from what the code appears to do (data may already be sorted, a join may
already be keyed correctly, an object may be reshaped upstream).

Tag every finding with its evidence basis:

- **[verified]** — confirmed against an artifact you actually inspected: a file's
  presence/absence, a recorded value, an explicit assertion in the code, a schema.
- **[inferred]** — deduced from reading code whose runtime behaviour you did not
  observe. Anything that depends on row order, join cardinality, object shape, or
  the contents of a data frame at runtime is [inferred] unless the code itself
  asserts it.

A finding cannot be a confirmed **BLOCK** on **[inferred]** evidence alone. If the
issue would be a BLOCK but rests on inference, label it **BLOCK?** (candidate
block) and state the exact one-line check the author can run to confirm or dismiss
it (e.g. "print the data frame and confirm the two groups are interleaved by
gene_id, not in aligned blocks"). Only **[verified]** issues, or **BLOCK?** issues
the author has confirmed, close the gate.

This prevents a plausible-but-wrong reading from blocking valid work, while still
surfacing the risk for the author to check.

## Referee output

Findings are tiered: BLOCK (verified data-integrity risk), BLOCK? (candidate
block resting on inference — needs an author check), MAJOR (a reviewer will
challenge this), MINOR (consistency/reporting). Each finding carries its
[verified]/[inferred] tag, names the figure/table/line it refers to, gives the
concrete fix, and — for BLOCK? — the one-line check to confirm or dismiss it.
