# bioinfo-paper-template

A forkable Claude Code template for bioinformaticians who write papers. It adds an
adversarial, multi-agent review pipeline on top of Claude Code: specialised
read-only referees check your statistics, your biology, and your reproducibility,
and a severity gate turns their findings into a clear pass/fail verdict.

Inspired by [clo-author](https://github.com/hugosantanna/clo-author) (a Claude Code
template for applied econometrics). This project keeps the contractor-mode +
worker/critic + quality-gate ideas and re-points them at computational biology.

> **Rename me.** Pick your own repo name before publishing — this is a working title.

## Status

This template currently ships **one pipeline phase built end-to-end: review.**
The full nine-phase pipeline is mapped in [ROADMAP.md](ROADMAP.md); the other
phases are designed but not yet implemented. The honest scope today is: a working,
field-adaptable review system you can drop into any bioinformatics paper project.

## Who it's for

Bioinformaticians running their own analyses (R/Python, conda) and writing toward
a journal, who want a repeatable, rigorous review step instead of ad-hoc checking.

## What's inside

```
.claude/
├── agents/      stats-referee, biology-referee, repro-referee  (read-only reviewers)
├── rules/       the standards the agents enforce (stats, repro, footguns, gate, …)
└── commands/    /review (run the pipeline)   /init-project (set up a new project)
docs/            INSTALL.md, CONCEPTS.md
CLAUDE.md.template, ROADMAP.md, LICENSE
```

## Quickstart

1. **Use this template** (GitHub: "Use this template" → create your repo), then
   clone it into — or alongside — your paper project so the `.claude/` folder sits
   at the project root.
2. Open Claude Code from the project root: `claude`
3. Run `/init-project` and answer the questions. It fills `domain-profile.md` and
   creates your `CLAUDE.md` for your field, organism, databases, and journal.
4. Add your data and scripts. When you have a results-bearing notebook or a
   manuscript section, run:
   ```
   /review path/to/notebook.qmd
   ```
   The three referees run, findings are consolidated, the gate issues a verdict.

New to agents, rules, commands, and gates? Read [docs/CONCEPTS.md](docs/CONCEPTS.md)
first — it explains the moving parts in plain language.

## Requirements

Claude Code installed and authenticated. See docs/INSTALL.md.

## License

MIT — see [LICENSE](LICENSE).
