---
description: One-time project setup. Interview the user about their field, organism, databases, and target journal, then fill in domain-profile.md and CLAUDE.md from the templates.
---

You are onboarding a newly forked copy of this template to a specific project.
Your job is to turn the placeholders into a real configuration by interviewing the
user, then writing two files.

## Step 1 — Interview

Ask the user, a few questions at a time (do not dump all at once):

1. What is the project about, in one or two sentences? (the working title)
2. What field / kind of analysis is it? (e.g. comparative genomics, variant
   calling, differential expression, structural bioinformatics)
3. What organism or system, and which reference assembly/annotation?
4. Which databases and resources will the project use? (and which version field
   matters for each)
5. What is the target journal, or the realistic target tier?
6. What languages and environment manager? (e.g. R + Python, conda/micromamba, renv)
7. What is the manuscript format? (e.g. LaTeX, Quarto)
8. Language for scientific writing, and for development?

If the user is unsure on any point, suggest a sensible default for their field and
move on; this file can be edited later.

## Step 2 — Write domain-profile.md

Rewrite `.claude/rules/domain-profile.md`, replacing every [PLACEHOLDER] with the
user's answers. Keep the section structure; remove the "FILL THIS IN FIRST"
banner once it is filled. Be concrete — name the actual databases, the actual
assembly, the actual journals.

## Step 3 — Write CLAUDE.md

From `CLAUDE.md.template`, create `CLAUDE.md` at the project root with the project
title, the "read these rules first" section intact (it is the same for every
project), and the architecture/state sections stubbed with the user's project in
mind. Leave the review-workflow section as-is.

## Step 4 — Confirm

Summarise what you wrote and tell the user the next step: add their data and
scripts, then run `/review <file>` once they have a results-bearing notebook or a
manuscript section. Remind them this template ships with ONE pipeline phase built
(review); the others are described in ROADMAP.md and are built one at a time.

Do not invent data, accessions, or results. This step only configures the project,
it does not do any analysis.
