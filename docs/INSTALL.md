# Install

## Requirements

- **Claude Code**, installed and authenticated. If `claude` opens a chat in your
  terminal, you are ready. (Claude Code runs on Linux/macOS and on Windows via
  WSL2. A very old Linux may lack a recent enough glibc/Node; WSL2 or a modern
  cloud environment avoids that.)

## Put the template into your project

The `.claude/` folder must sit at the **root of the project** you open Claude Code
in — it is read only from `./.claude/`, not from a subfolder.

Two common layouts:

**A · The template *is* the project root.** Use the GitHub "Use this template"
button, clone your new repo, and put your data and scripts inside it.

**B · Add it to an existing project.** Copy the template's `.claude/` folder,
`CLAUDE.md.template`, and (optionally) `ROADMAP.md` and `docs/` into your existing
project root, merging with anything already there. The `.claude/` folder ends up
directly at the root.

After copying, confirm the layout:

```bash
find .claude -type f | sort
```

You should see the agents under `.claude/agents/`, the rules under
`.claude/rules/`, and the commands under `.claude/commands/` — with paths starting
at `.claude/`, not nested under another folder.

## First run

```bash
cd /path/to/your/project   # the root, where .claude/ lives
claude
```

Then, inside Claude Code:

```
/init-project
```

Answer the questions; it fills `domain-profile.md` and writes your `CLAUDE.md`.
Verify the commands are registered by typing a single slash — `review` and
`init-project` should appear:

```
/
```

## Updating

This template is field-agnostic except for `domain-profile.md` and your
`CLAUDE.md`. To pull improvements to the rules or agents later, replace the generic
files; your `domain-profile.md` and `CLAUDE.md` are yours to keep.
