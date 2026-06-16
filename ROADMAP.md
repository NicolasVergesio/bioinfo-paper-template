# Roadmap — the nine-phase pipeline

A computational-biology paper moves through nine phases, from raw data to a
submitted manuscript. Each phase is built on the same pattern: one or more
**workers** that create, paired with one or more **critics** that review (read-only,
so they cannot edit what they judge), governed by one or more **rules**, and
optionally driven by a **slash command** and closed by a **quality gate**.

Build phases **one at a time**, each working end-to-end before starting the next.
Resist building all nine on paper — a phase you have run teaches more than nine you
have only written.

## Status overview

| # | Phase | Worker(s) | Critic(s) | Key rule(s) | Command | Status |
|---|-------|-----------|-----------|-------------|---------|--------|
| 1 | Literature | librarian | librarian-critic | domain-profile | `/discover` | planned |
| 2 | Data (dedicated) | data-engineer | data-critic | repro-provenance | `/data` | planned |
| 3 | QC + exploration | explorer | explorer-critic | stats-rigor, footguns | `/explore` | planned |
| 4 | Analysis design + stats plan | strategist | strategist-critic | stats-rigor (pre-spec) | `/strategize` | planned |
| 5 | Run pipeline | coder | coder-critic | footguns, repro-provenance | `/analyze` | planned |
| 6 | Figures + tables | figure-maker | figure-critic | stats-rigor (reporting) | `/figures` | planned |
| 7 | Writing | writer | writer-critic | domain-profile, journal-profile | `/write` | planned |
| 8 | **Review** | — | stats-referee, biology-referee, repro-referee | stats-rigor, repro-provenance, footguns, review-gate | `/review` | **BUILT** |
| 9 | Submission | submission-prep | submission-critic | journal-profile, repro-provenance | `/submit` | planned |

## Dependencies between phases

Phases are mostly sequential, with one notable feed-forward: **Literature feeds
Data** — the papers you read determine which reference datasets you pull. Otherwise:
Data → QC → Design → Pipeline → Figures → Writing → Review → Submission. Review can
be run at any point on whatever exists; it does not require the earlier phases to be
complete.

## Per-phase detail

### 1 · Literature — `/discover` *(planned)*
Worker surveys prior work and locates the gap the paper fills. Critic checks
coverage and honesty of the novelty framing. Output: a literature map + a stated
gap. (Note: the *review* phase's `biology-referee` already judges novelty framing;
this phase produces it.)

### 2 · Data — `/data` *(planned, dedicated)*
The phase that is heavier in bioinformatics than in econometrics and warrants its
own agent. Worker fetches and versions inputs, building a `data/accessions.tsv`
manifest (source, accession, version/release, date, checksum). Critic is the
reproducibility check on provenance. Output: a versioned, manifested dataset.

### 3 · QC + exploration — `/explore` *(planned)*
Worker runs quality control and exploratory analysis. Critic flags sanity issues
and premature conclusions. Output: a QC report + exploratory findings.

### 4 · Analysis design + stats plan — `/strategize` *(planned)*
Worker writes the analysis plan **before** running comparisons: which tests, which
corrections, which thresholds, which unit of analysis. Critic pressure-tests the
design. This is where `stats-rigor.md`'s pre-specification clause lives. Output: a
pre-registered analysis plan.

### 5 · Run pipeline — `/analyze` *(planned)*
Worker implements the analysis. Critic applies `bioinformatics-footguns.md`
(coordinate systems, strand, join cardinality, reference build) and checks
determinism. Output: the computed results.

### 6 · Figures + tables — `/figures` *(planned)*
Worker produces publication figures and tables programmatically. Critic checks
figure↔number consistency and that effect sizes and n are shown, not just stars.
Output: the display items.

### 7 · Writing — `/write` *(planned)*
Worker drafts manuscript sections. Critic checks claims against the data and the
domain. Output: a manuscript draft.

### 8 · Review — `/review` ✅ **BUILT**
The three referees run in parallel on a target (notebook, results section, or
manuscript), findings are consolidated and de-duplicated, and `review-gate.md`
issues the verdict. Findings are tagged [verified] vs [inferred]; an inferred issue
that would block is reported as **BLOCK?** with a one-line check rather than closing
the gate on inference alone. This is the worked example for how every other phase
should be built.

### 9 · Submission — `/submit` *(planned)*
Worker assembles the submission against the target journal's requirements
(`journal-profile.md`): data/code availability statements, accessions, reporting
summary. Critic verifies completeness. Output: a submission-ready package.

## How to build the next phase

1. Pick the phase (suggested next: **Data**, phase 2 — it connects directly to the
   reproducibility findings the review phase already surfaces).
2. Write the worker agent in `.claude/agents/` and its critic, both read-only for
   the critic (`tools: Read, Grep, Glob`).
3. Write or reuse the rule(s) it leans on in `.claude/rules/`.
4. Optionally add a slash command in `.claude/commands/` and a gate component.
5. Run it on something real, find where it over- or under-reaches, and fix the
   rule — not the code. (See how the review phase's [verified]/[inferred]
   distinction came from exactly this loop.)
