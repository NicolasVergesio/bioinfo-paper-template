---
description: Run the three review referees on a notebook, results section, or manuscript draft, then apply the severity gate to issue a pass/fail verdict.
---

You are orchestrating a multi-agent review. The target under review is:

$ARGUMENTS

If no target was given above, ask which file or section to review, then stop.

## Step 1 — Run the referees

Launch all three review agents on the target. They are read-only and independent;
run them in parallel and collect their findings:

- `stats-referee` — test selection, multiple-testing correction, effect sizes,
  sample sizes, unit-of-analysis/pseudoreplication, and tool/method confounds
  (especially pLDDT/MSA-depth).
- `biology-referee` — mechanistic plausibility, literature consistency, novelty
  framing, over-claiming, internal narrative coherence.
- `repro-referee` — number→script traceability, accessions + versions, locked
  environments, determinism.

Also apply `.claude/rules/bioinformatics-footguns.md` to any data-handling code in
the target (coordinate systems, strand, join cardinality, reference build).

## Step 2 — Consolidate

Merge the findings into one list. De-duplicate where two referees flag the same
underlying issue. Keep each finding's severity tag (BLOCK / MAJOR / MINOR) and the
exact figure/table/line it refers to.

## Step 3 — Apply the gate

Apply `.claude/rules/review-gate.md` to the consolidated findings and state the
verdict (PASS or BLOCKED) at the very top of your output, before the findings.

## Output format

```
VERDICT: <PASS | PASS pending checks | BLOCKED>  — <one-line reason>

BLOCK    (n)   ← verified; must be empty to pass
BLOCK?   (n)   ← inferred; each needs an author check before it counts
MAJOR    (n)
MINOR    (n)

[findings, grouped by severity, each:
   severity · [verified|inferred] · location · one-sentence problem · concrete fix
   and for BLOCK?: the one-line check the author runs to confirm or dismiss it]

Next action: <the single highest-leverage fix or check>
```

Every finding must carry a [verified] or [inferred] tag per
`.claude/rules/stats-rigor.md`. A finding seen only by reading code (row order,
join cardinality, object shape, data-frame contents at runtime) is [inferred] and,
if it would otherwise be a BLOCK, is reported as BLOCK? with its check — not as a
confirmed BLOCK.

Do not soften findings to reach a PASS. The verdict reports reality; it does not
negotiate it.
