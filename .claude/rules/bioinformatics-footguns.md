# Rule — bioinformatics footguns (for the coder / coder-critic pair)

The class of bugs that pass tests, look right, and silently corrupt results.
The coder-critic treats each of these as a checklist item on any data-handling
code.

## Coordinate systems

- 0-based half-open (BED, BAM, most Python) vs 1-based inclusive (GFF/GTF, VCF,
  most genomics text, residue numbering). State the convention of every input
  and every output; flag any arithmetic that mixes them.
- Off-by-one in residue/position mapping (CDS → protein, transcript → genome) is
  the single most common silent error. Any mapping function gets an explicit
  test on a known case.

## Strand

- Negative-strand features need reverse-complement and coordinate flipping.
  Verify strand handling wherever sequence is extracted or positions are
  compared; a strand bug looks like a real biological signal.

## Joins and cardinality (high priority)

- Isoform↔protein, transcript↔gene, insertion↔transcript are many-to-one or
  many-to-many. Before every join, state the expected cardinality and assert it
  (e.g. `dm`/`validate` key checks in R, or an explicit row-count assertion).
- A join that silently fan-outs (rows multiplying) or drops rows changes every
  downstream count. Row counts are logged before and after every join.
- Define the unit of analysis explicitly and keep it consistent with the stats
  plan (see stats-rigor.md): do not let a transcript-level join inflate a
  protein-level n.

## Reference build / source consistency

- All inputs share the same assembly and annotation release; mixing builds
  (e.g. GRCh37 coordinates against GRCh38 models) is a finding.
- Identifier versioning (ENST/ENSP version suffixes, UniProt isoform suffixes)
  is handled deliberately, not stripped by accident.

## Provenance tagging

- Derived columns carry a source tag (e.g. a `*_source` column recording which
  predictor/database produced a value) so the verifier can trace it. Untraceable
  derived values are a finding.

## Determinism

- Any sampling, shuffling, or frame selection sets a recorded seed
  (see repro-provenance.md).

## Numerical reporting

- Counts in code match counts in the manuscript. If a filter drops rows, the
  before/after counts are logged and reconcilable with every n stated in the text.
