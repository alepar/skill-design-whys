---
name: design-whys
description: Use when local fixes in one area keep failing or repeating (a step-back in a review or fix loop, a third special case on the same rule, two fixes that undo each other) and you need to decide between another local fix and a redesign
---

# Design Whys

## Overview

A local fix can keep a flawed design alive. This technique decides between another local fix and a redesign by
starting from the design, not from the patch: describe the design in which the defect could not occur, find what
really stands in the way of it, and recommend the largest step toward it that removes the harm now.

**Goal:** a recommended fix, as large as the evidence allows, and a plain statement of what blocks anything larger.

**Done:** an answer with the five parts below, each claim about the code cited by file and line.

## When to use, and when not

Use it when local fixing has already been tried:

- a forced step-back in a fix loop, or a review loop that keeps reopening the same area;
- the proposed fix would be the third exception to one rule;
- two fixes undo each other;
- the fix lands in a different component from the one where the defect shows.

Do not use it as the default way to fix a defect. In a trial on thirteen landed fixes, a strong model asked only
"how should this be fixed?" was closest to the owner's fix overall. This technique was the closest of four approaches
in the cases where the owner went on to change a rule or another component, and the furthest where the owner fixed
locally: it recommends more than a local fix needs, and it loosened about four times as many rules the owner wanted
kept. Use it where a redesign is a live possibility, and read its answer knowing which way it leans.

## Who runs it

A fresh agent that wrote neither the fix nor the finding, on the strongest model tier you have, with the code open.
In trials the model tier and the fresh context mattered more than any wording. The agent is read-only: it returns a
recommendation and changes nothing. (Hard rule: a change made during the analysis is a side effect outside the task.)

Give it the defect, the confirmed facts and the earlier fixes in the same area. Leave out any fix someone has already
proposed: a fix seen first tends to be the fix chosen.

## The technique

1. **Target design.** Describe the simplest design in which this defect, and the earlier fixes of its kind, could not
   occur. Leave migration cost aside for this step. Say what that design gives up.
2. **Obstacles.** List what stands between the current code and that design: rules, contracts, recorded formats,
   callers, documents. For each one, find in the code who relies on it and what would break. An obstacle you cannot
   show evidence for is not an obstacle. The burden of proof is on keeping the current design, not on changing it.
   A line that restates a rule is not evidence for it, and "this cannot happen in practice" needs a source.
3. **Fix.** Recommend the largest step toward the target design that removes the reported harm now, in the component
   the product's own stated principles assign it to. A local patch is the right answer only when you can name the
   obstacle that blocks every larger step, or when the target design is the current design. Say which.
4. **Harm check.** Run the reported failure against your fix: does the harm go away, including for whoever is already
   affected (recorded runs, stored data, existing users), and what fails next once this failure is gone?
5. **Owner question.** If the fix changes documented behaviour, a recorded format or a public API, that is the
   product owner's decision. Still recommend the whole fix and the answer you would give, then state the question.
   (Hard rule, a reserved decision: do not apply such a change. It limits what is applied, not what you recommend.)

Everything outside the two hard rules is guidance. Depart from it when the case calls for it, and say why.

## The answer

Return these parts. When a workflow calls this technique, its code defines the shape and renders it into the prompt;
use that rendering and do not restate the shape by hand.

| Part | Content |
|---|---|
| `target_design` | the design from step 1 and what it gives up |
| `obstacles` | each obstacle, where it is stated, who relies on it, what would break |
| `fix` | the whole recommended fix, and whether it is the target design, a step toward it, or a local patch |
| `harm_check` | what the fix does for those already affected, and what fails next |
| `owner_question` | the decision that belongs to the owner, with the answer you recommend; or none |

## Reading the answer

The answer leans toward change. Before acting on it, check the two things it gets wrong most often:

- **A rule it loosens that should stand.** For each rule the fix removes or loosens, look at the obstacle entry. If
  the entry says nothing relies on it, check that claim.
- **More than the defect needs.** If a local fix has not been tried and would remove the harm, the local fix may be
  the right call. The answer's own step 3 says what blocks a larger step; it does not say a larger step is needed.

## Common mistakes

| Mistake | Instead |
|---|---|
| Starting from the patch and asking whether it is enough | Start from the target design and work back. |
| Keeping a rule because much relies on it | Reliance is the cost of the change. Show what would break. |
| A comment or design note that restates the rule is taken as its justification | Find who relies on it and what breaks without it. |
| The fix shrinks to the part that needs no decision | Recommend the whole fix; ask about the reserved part. |
| The fix is clean and the reported failure still happens | Run the failure against the fix before filing it. |
| Every defect gets this treatment | Use it where local fixing has already been tried. |

## Related skills

- `systematic-debugging` finds the cause of a failure. Use it first when the cause is not yet known.
- `super-roast` and the fix-loop step-back decide between a local fix and a redesign across many findings. This is
  the technique for that step-back.
