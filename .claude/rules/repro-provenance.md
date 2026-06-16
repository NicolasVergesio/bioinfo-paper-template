# Rule — reproducibility & data provenance

The standard the `repro-referee` enforces. The goal: a third party (or you, in a
year) can regenerate every number in the paper from the deposited artifacts.

## Every number traces to a script

- No figure value, table cell, or in-text statistic exists without a script that
  produces it from a recorded input. The verifier should be able to follow
  number → script → input file → accession+version.
- Hard-coded numbers in the manuscript that are not emitted by a script are a
  finding.

## Accessions and versions

- Every external dataset is cited by accession AND version/release:
  Ensembl assembly + release, UniProt release, Dfam version, RepeatMasker
  version + library, AlphaFold model version, PDB IDs, GTEx version, DisProt /
  MobiDB / CoDNaS releases.
- A `data/accessions.tsv` (or equivalent manifest) lists every input with its
  source, accession, version, download date, and checksum where available.

## Environments are locked

- The R environment is captured (`renv.lock`), and the conda/micromamba
  environment is exported (`conda env export --no-builds > environment.yml`).
- No analysis is complete without a lockfile committed alongside it. "It ran on
  my cluster" is not reproducibility.

## Determinism

- Every step that uses randomness sets and records a seed (sampling of genomic
  TEs, bootstrap, train/test splits, six-frame translation selection, etc.).
- Re-running the pipeline on the recorded inputs reproduces the recorded outputs
  bit-for-bit where the tools allow, or within a stated tolerance where they
  don't.

## Pipeline structure

- Multi-step analyses are expressed as a Snakemake/Nextflow DAG (or at minimum a
  numbered, ordered set of scripts with explicit inputs/outputs), not a folder of
  scripts run by memory.
- A `Replication/` package can be assembled that, given the manifest + lockfiles,
  reruns end to end.

## Submission readiness

- A data-availability statement and a code-availability statement exist and name
  the repository/DOI (e.g. Zenodo) and any database depositions.
- For journals requiring it, a reporting summary / checklist is filled.

## Referee output

Tiered BLOCK / MAJOR / MINOR, each naming the missing artifact and the fix.
A missing lockfile or an un-versioned accession is at least MAJOR.
