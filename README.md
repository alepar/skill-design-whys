# skill-design-whys

An agent skill for a step-back: deciding between another local fix and a redesign when local fixes in one area keep
failing or repeating. `design-whys` starts from the design instead of the patch. It describes the design in which the
defect could not occur, puts the burden of proof on whatever stands in the way of it, and recommends the largest step
toward it that removes the harm now.

Status: experimental. In a trial on thirteen landed fixes, scored blind against what the owner did, this shape was
the closest of four approaches where the owner went on to change a rule or another component, and the furthest where
the owner fixed locally. It leans toward change, and it loosened more rules the owner wanted kept than a plain "how
should this be fixed?" did. Use it where local fixing has already been tried, not as the default for every defect.
An earlier, rule-by-rule version of this skill erred the other way (too cautious); it is in the history.

## Install

Copy or symlink `skills/design-whys` into the skills directory of your harness:

```sh
git clone https://github.com/alepar/skill-design-whys
ln -s "$PWD/skill-design-whys/skills/design-whys" ~/.claude/skills/design-whys   # Claude Code
ln -s "$PWD/skill-design-whys/skills/design-whys" ~/.codex/skills/design-whys    # Codex
```

Any harness that reads `SKILL.md` folders can load it the same way.

## Use

Ask for it by name ("run design-whys on this defect"), or `/design-whys` in Claude Code. Give it the defect, the
confirmed facts and the earlier fixes in the same area, and leave out any fix already proposed.
