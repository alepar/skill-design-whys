---
name: design-whys
description: Use when deciding how to fix a defect (five whys, root cause, step-back, local fix or redesign) and its proposed fix adds a guard, cap, special case or exception, lands in a different component from the one where the defect shows, repeats or undoes an earlier fix, or touches an interface, contract or recorded format, and before accepting a "local fix or redesign" call in a review loop
---

# Design Whys

## Overview

A fix can keep a wrong design rule alive, and it can remove a right one. This technique traces a defect down to the
design rules it passes through and judges each rule on evidence before the fix is chosen.

It is five whys with two changes. The chain ends at design rules instead of at one root cause. And each rule is judged
on evidence you go and collect, because reasoning about a rule without new information mostly confirms what you
already thought.

**Goal:** the fix that follows from the rules that should stand, and a plain statement of which rule it changes.

**Done:** a record that names each rule on the chain, where it is stated, the evidence for and against it, a verdict,
and the fix. Someone who has the code can check every line of it.

**What it buys, and what it costs.** In a trial on nine landed fixes, a strong model asked only "how should this be
fixed?" reached the owner's fix at least as often as this technique did. What the technique added was a record
someone can check, fewer sound rules loosened, and a simplest-design note that often described where the product
went next. Its cost was caution: its fixes kept rules the owner went on to change, and left more to the owner than
the owner needed. Steps 4 and 5 are written against that.

## When to use

- The proposed fix adds a guard, a cap, a retry, a special case or an exception to an existing rule.
- The fix lands in a different component from the one where the defect shows (the test tool is changed for an engine
  behaviour, the caller for a callee's behaviour).
- The same area was fixed before, or two fixes undo each other.
- The defect touches an interface, a contract, a recorded format or shared data.

Do not use it for a typo, an off-by-one, or a fix that restores documented behaviour. Match the depth to the size of
the problem: a rule change costs more than a patch, and can move a risk somewhere else.

## Who runs it

- **A fresh agent** that wrote neither the fix nor the finding, on the strongest model tier you have. This is a
  judgment task, and in trials the model tier mattered more than any wording.
- **Hold the proposed fix back.** Give the agent the defect and the confirmed facts. Show it the proposed fix only
  after it has its own verdicts, then ask how they differ. A fix seen first tends to be the fix chosen.
- **Read-only.** The agent returns a record. It changes nothing.

## The technique

1. **Chain.** Trace why the system behaves this way. Each answer is the cause of the answer before it, with file and
   line. Stay on why the system does this; leave out why nobody noticed (tests, process). Follow the chain through
   every component it touches, including one the report treats as correct. Stop at design rules: deliberate choices
   stated in a comment, a doc or a test, or evident from the structure. There is usually more than one. List each.
   The product's stated principles (a vision, a routing rule for which component owns what) are rules on the chain
   too, and they outrank a local comment.
2. **Reason.** For each rule, find where it is stated and why it was made: the comment, the doc, the test that pins
   it, the commit that added it. If you cannot find the reason, say so. A rule with an unknown reason is not yet a
   rule to remove, and not yet a rule to defend.
3. **Evidence.** This step is what changes verdicts. For each rule, look for:
   - **Sibling paths.** How is the same situation handled elsewhere in the codebase? A sibling path that already
     applies a different rule is the strongest evidence you can find.
   - **Reliance.** What depends on the rule outside this code path: callers, documents, tests, recorded data.
   - **Fit.** Does the reason from step 2 hold for the case in front of you, or was the rule made for another case?
     Test the reason, not the rule's wording: a different rule may serve the same reason better.
   - **Earlier exceptions.** How many times has this rule already been narrowed or special-cased? A rule on its
     third exception is evidence for replacing it, and another exception is the fix to distrust.

   These do not count as evidence:
   - a line that only restates the rule, whether it is a comment, a test name or a design note;
   - "this cannot happen in practice", without a source;
   - the proposed fix's own argument.
4. **Verdict.** For each rule: **keep**, **narrow** (keep it for the case it was made for and change it for this one)
   or **replace**. Keep is a normal verdict, and it needs evidence as much as the others do. Keep is also the
   verdict this technique gives too often: when a sibling path already applies a different rule, or the rule's reason
   does not hold for this case, the evidence says narrow or replace, and what relies on the rule is the cost of the
   change, not a reason against it.
5. **Fix.** Choose the fix that follows from the verdicts, in the component the product's own principles assign it
   to. Then run the reported failure against it: does the harm go away, including for whoever is already affected
   (recorded runs, stored data, existing users), and what fails next once this failure is gone? A fix that leaves the
   reported harm in place is not the fix, however few rules it touches. Say whether the fix changes a rule or
   patches inside the rules, and name the rules it deliberately leaves alone.
6. **Simplest design.** In two or three sentences, describe the simplest design in which this defect could not occur,
   and what it would give up. If the rule it removes is already on its third exception, or the design is within
   reach of this fix, weigh it as a candidate for step 5. Otherwise it is a note for the person who owns the product.

## The record

Return these fields. When a workflow calls this technique, its code defines the shape and renders it into the prompt;
use that rendering and do not restate the shape by hand.

| Field | Content |
|---|---|
| `chain` | the steps, each with its location |
| `rules` | for each rule: the rule, where it is stated, its reason (or "not found"), the evidence, the verdict |
| `fix` | what to change: the whole fix you recommend, including any part that needs a decision |
| `harm_check` | what the fix does for those already affected, and what it leaves broken |
| `changes_rule` | the rule the fix changes and where it is stated, or none |
| `keeps` | rules left alone on purpose, with one reason each |
| `simplest_design` | the note from step 6 |
| `differs_from_proposed` | filled after the proposed fix is shown: same, narrower or different, and why |
| `needs_decision` | true when the hard rule below applies, with the question to ask and the answer you recommend |

## Hard rules

Two rules are hard. Everything else here is guidance: depart from it when the case calls for it, and say why in the
record.

- **Read-only.** A change made during the analysis is a side effect outside the task.
- **A reserved decision.** A `narrow` or `replace` verdict on documented behaviour, a recorded format or a public API
  belongs to the person who owns the product. Report it with `needs_decision`. Do not apply it.

The reserved decision limits what gets applied. It does not limit what you recommend: state the fix you would choose
and the answer you would give, then ask. Do not shrink the fix to the part that needs no decision, and do not turn a
recommendation into an open question because it touches documented behaviour.

## Have a second reader check the record

Rereading your own record adds little. A different agent, with the code open and before any proposed fix is shown,
opens the cited locations and checks:

- each verdict cites evidence, and none of it is a restatement of the rule;
- the sibling search names the paths it looked at;
- each `keep` was examined as hard as each `replace`;
- every "cannot happen" has a source;
- the fix removes the reported harm.

A verdict that fails a check goes back to the author with the missing evidence named. The author collects it and
restates that rule's entry, and the fix if it changes.

The reader tests evidence; it does not vote for caution. In the trial the reader corrected citations in every record
and turned a wrong `keep` into a `narrow`, and it also pushed authors to withdraw sound parts of a fix and hand them
to the owner as questions. So:

- A challenged claim that cannot be proved from what is available stays in the record, marked "inferred". It is not
  withdrawn for lack of proof.
- After a revision the record still recommends one whole fix. If the revision only moved parts of the fix into
  `needs_decision`, the reader's challenge was about evidence and the recommendation stands.

## Common mistakes

| Mistake | Instead |
|---|---|
| The chain turns to "why wasn't it caught" | Stay on why the system behaves this way. Test gaps are a separate question. |
| A comment that restates the rule is taken as its justification | Find what the rule protects and who relies on it. |
| "It can't happen in practice" settles a verdict | Source it, or drop it. |
| The rule that is easiest to see gets changed | Compare what relies on each candidate rule. |
| A rule is dropped because its reason was not found | Find the reason first. |
| The proposed fix is read first | Verdicts first, then the comparison. |
| The fix shrinks to the part that needs no decision | Recommend the whole fix; ask about the reserved part. |
| A rule is kept because much relies on it | Reliance is the cost of the change. The reason and the siblings decide. |
| The fix is clean and the reported failure still happens | Run the failure against the fix before filing it. |
| Every defect gets this treatment | Use the triggers above. |

## Related skills

- `systematic-debugging` finds the cause of a failure. Use it first when the cause is not yet known.
- `super-roast` and the fix-loop step-back decide between a local fix and a redesign across many findings. Use this
  technique inside a step-back when one defect, or one cluster of findings, needs its owning rule judged.
