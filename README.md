# skill-design-whys

An agent skill for deciding how to fix a defect. `design-whys` is five whys with two changes: the chain ends at the
design rules the defect passes through instead of at one root cause, and each rule gets a keep, narrow or replace
verdict that has to rest on evidence collected from the code.

Use it when a proposed fix adds a guard, cap or special case, lands in a different component from the one where the
defect shows, repeats or undoes an earlier fix, or touches an interface or recorded format. The skill text says who
should run it (a fresh agent that has not seen the proposed fix), what the record contains, and what a second reader
checks.

Status: experimental. The wording has not yet been shown to beat a plain step-back question on defects it was not
tuned on.

## Install

Copy or symlink `skills/design-whys` into the skills directory of your harness:

```sh
git clone https://github.com/alepar/skill-design-whys
ln -s "$PWD/skill-design-whys/skills/design-whys" ~/.claude/skills/design-whys   # Claude Code
ln -s "$PWD/skill-design-whys/skills/design-whys" ~/.codex/skills/design-whys    # Codex
```

Any harness that reads `SKILL.md` folders can load it the same way.

## Use

Ask for it by name ("run design-whys on this defect"), or `/design-whys` in Claude Code. Give it the defect and the
confirmed facts; hold the proposed fix back until it has returned its verdicts.
