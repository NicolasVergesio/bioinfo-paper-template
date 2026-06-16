# Rule — journal profile

Submission requirements by venue. The `submit` workflow reads the active venue
block and builds the checklist from it. Confirm details against the journal's
current author guidelines at submission time — these change.

## Nature (and Nature flagship)

- Methods are a separate section after the main text; main text is tight, with
  most procedural detail in Methods and Extended Data.
- Extended Data: up to ~10 display items, each with a full legend; referenced
  from the main text.
- Mandatory: Data Availability statement, Code Availability statement, and a
  filled Reporting Summary.
- Database depositions (sequences, structures, expression) require accessions
  before acceptance; code is typically deposited (e.g. Zenodo DOI).
- Novelty bar: a new mechanism, not an extension of a recent paper. The novelty
  framing must state explicitly what is new relative to the closest prior work.

## Nature Communications / Genome Biology

- Similar availability and reporting requirements; more generous length and
  display-item budget than the flagship.
- Methods integrated or appended depending on venue; data/code availability
  mandatory.

## Molecular Biology and Evolution (MBE)

- Strong expectation of explicit evolutionary models, divergence estimation
  methods, and tests; supplementary methods detailed.
- Data and code availability required.

## Nucleic Acids Research (NAR)

- For database/tool papers: a working resource, documentation, and availability.
- For research papers: full methods and availability.

## Bioinformatics / BMC Bioinformatics

- Method/tool focus: source code, installation, a worked example, and benchmark
  comparison to existing tools are expected.

## Cross-venue invariants

- Figure↔text numerical consistency (the verifier must pass).
- All accessions and tool versions present (repro-provenance.md).
- Statistical reporting complete (stats-rigor.md).
