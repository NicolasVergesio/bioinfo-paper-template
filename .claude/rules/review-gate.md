# Rule — review gate (severity-based)

This rule converts a consolidated set of review findings into a binary verdict.
It is applied by the `/review` command after the referees have run. There is no
weighted average and no numeric score — severity alone decides.

## Severity definitions

- **BLOCK** — the result, as it stands, may be wrong or untrustworthy, and the
  finding is **[verified]** against an inspected artifact (a missing file, a
  recorded value, an explicit assertion). Data-integrity risks, confounds that
  could fully explain the headline result, claims that contradict the project's
  own data, numbers with no traceable source. A BLOCK is a closed gate.
- **BLOCK?** — would be a BLOCK, but rests on **[inferred]** evidence: a bug seen
  only by reading code whose runtime behaviour was not observed (row order, join
  cardinality, object shape, data-frame contents). It carries a one-line check the
  author runs to confirm or dismiss it. A BLOCK? does **not** close the gate on its
  own — it is surfaced as a required check.
- **MAJOR** — a competent reviewer will challenge this and could reject over it,
  but it does not by itself invalidate the result. Missing effect sizes, an
  untested obvious alternative, an un-versioned accession, a missing lockfile,
  weak novelty framing.
- **MINOR** — consistency, reporting, or polish. Reused table numbers, mislabeled
  panels, a count that doesn't reconcile by a handful of rows, naming
  inconsistencies.

## The gate

The verdict is determined by the highest-severity *confirmed* finding. A BLOCK?
must be resolved by the author (the check run, the issue confirmed or dismissed)
before it can affect the verdict:

| Condition | Verdict |
|---|---|
| One or more **[verified]** BLOCK findings (or confirmed BLOCK?) | **BLOCKED** |
| Only BLOCK? (unconfirmed), MAJOR, MINOR | **PASS pending checks** — run the BLOCK? checks before trusting the result |
| No BLOCK, no BLOCK?, any MAJOR/MINOR | **PASS (with required revisions)** |
| No BLOCK, no BLOCK?, no MAJOR | **PASS (clean)** |

In words: **any single verified BLOCK closes the gate.** A BLOCK? does not close it
by itself — but the result is not trustworthy until the author runs the stated
check, so the verdict is held as "pending checks", not a clean pass. No quantity of
MINOR findings can close the gate, and no quantity of clean components can open it
while a verified BLOCK stands.

## Why severity, not a score

In computational biology, validity is not gradual. A confounded metric or a join
that inflates n does not make a result "15% worse" — it makes it possibly false.
Averaging would let three MINOR findings numerically mask one BLOCK, which is
exactly the failure mode this gate exists to prevent. Severity preserves the
distinction between "needs polish" and "may be wrong".

## Submission threshold

A result may advance toward submission only when: zero BLOCK, zero MAJOR, and the
`repro-referee` and `stats-referee` both return clean. MINOR findings may remain
but should be enumerated in the submission checklist.
