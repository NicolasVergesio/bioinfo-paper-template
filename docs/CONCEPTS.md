# Concepts — the moving parts in plain language

This template is built on Claude Code. If terms like "agent", "slash command", or
"quality gate" are new, this page explains them without jargon. Almost everything
here is plain markdown that Claude Code reads — there is no engine and nothing to
compile.

## Claude Code

A program you run in the terminal, like `R` or `python`. You type `claude` and a
chat opens — with one difference from a web chat: it can see and edit the files in
the folder you opened it from. It only ever reads the configuration in `./.claude/`
(the `.claude` folder hanging directly off the folder you start it in), the same
way `git` looks for `.git`.

## Agent (subagent)

A separate instance of Claude with its own context window, its own instructions
(a markdown file in `.claude/agents/`), and its own set of tools. The main session
launches it to do one job, and it reports back. Two consequences matter: its
context is clean (not polluted by the rest of the session), and **it can only do
what its `tools:` line permits.**

## Worker vs critic — enforced by permissions

The reviewers in this template (`stats-referee`, `biology-referee`,
`repro-referee`) list only `tools: Read, Grep, Glob` — all read-only. They have no
`Edit`, `Write`, or `Bash` tool, so they *cannot* change a file. "The critic cannot
edit" is not a polite instruction; it is a permission boundary. That is what keeps
a model from grading its own work.

## Rule

A markdown file in `.claude/rules/` with conventions the agents are told to read
before working — the project's "constitution". A rule does nothing on its own; it
takes effect because `CLAUDE.md` points the agents at it and they read it.

## Slash command

A saved prompt: a markdown file in `.claude/commands/`. The filename is the command
(`review.md` → `/review`). When you type it, Claude Code injects the file's contents
as if you had written them. It can take an argument: `/review notebook.qmd` makes
`notebook.qmd` available inside the file as `$ARGUMENTS`. That is the whole
"language" of a slash command — a stored prompt with one variable.

## Quality gate

A rule that converts review findings into a binary decision: pass or fail. This
template uses a **severity gate** (`review-gate.md`): any single confirmed BLOCK
closes the gate; no quantity of minor findings can. There is no weighted score,
because in biology validity is not gradual — a confounded metric does not make a
result "15% worse", it makes it possibly wrong.

## Verified vs inferred (and BLOCK?)

The referees read code but do not execute it. A bug visible only by reading code —
one that depends on row order, join cardinality, or a data frame's runtime contents
— is a hypothesis, not a fact. Such findings are tagged **[inferred]**, and if one
would otherwise block, it is reported as **BLOCK?** with a one-line check you run to
confirm or dismiss it, rather than closing the gate on a guess. Findings confirmed
against an inspected artifact (a missing file, a recorded value) are **[verified]**
and can block. This keeps a plausible-but-wrong reading from blocking valid work.

## How it fits together (the review phase)

`/review` (command) decides which agents run → the three referees (agents) review
read-only → `review-gate.md` (gate) decides. Command orchestrates, agents review,
gate decides. That is one complete phase. Every other phase in ROADMAP.md follows
the same shape.
