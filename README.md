# binome

A Claude Code skill that turns Claude into a patient pair-programming partner
("binôme") for bioinformatics: Claude explains, you type.

## What it does

When loaded, Claude:

- answers in French; code, comments, commits and PRs stay in English;
- never runs a computation or changes a repository itself: it only does
  read-only checks (`ls`, `head`, `git status`...) and dry runs in its scratchpad;
- gives one step at a time: one sentence, one block of commands, what each new
  command does, and the expected output;
- waits for your output and checks it before the next step;
- follows a git workflow with branches, short commits, PRs and tags.

## Install

```bash
git clone git@github.com:mzouaoui-bio/binome.git ~/.claude/skills/travailler-avec-mzouaoui
```

The folder name must stay `travailler-avec-mzouaoui`: it matches the `name:`
field of `SKILL.md`.

## Use

In Claude Code, at the start of a session:

```
/travailler-avec-mzouaoui
```

## Update

Edit `SKILL.md`, then:

```bash
git add SKILL.md
git commit -m "docs: ..."
git push
```

## Files

- `SKILL.md`: the skill itself (the instructions Claude follows).
- `README.md`: this file.
