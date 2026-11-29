# design-first (draft, not a skill yet)

A step-back prompt that starts from the target design and puts the burden of proof on keeping the current one.
Tried on thirteen landed fixes: it was the closest of four approaches where the owner redesigned and the furthest
where the owner fixed locally, and it loosened more rules the owner kept. A candidate for a forced step-back after
local fixes have failed; not a default for every defect.

The defect below is one of a run of fixes in the same area; the earlier ones are listed with it. Do not start from a
patch. Start from the design.

1. **Target design.** Describe the simplest design in which this defect, and the earlier fixes of its kind, could not
   occur. Leave migration cost aside for this step. Say what that design gives up.
2. **Obstacles.** List what stands between the current code and that design: rules, contracts, recorded formats,
   callers, documents. For each one, find in the code who relies on it and what would break. An obstacle you cannot
   show evidence for is not an obstacle. The burden of proof is on keeping the current design, not on changing it.
3. **Fix.** Recommend the largest step toward the target design that removes the reported harm now, in the component
   the product's own stated principles assign it to. A local patch is the right answer only when you can name the
   obstacle that blocks every larger step, or when the target design is the current design; say which.
4. **Harm check.** Run the reported failure against your fix: does the harm go away, including for whoever is already
   affected, and what fails next once this failure is gone?
5. **Owner question.** If the fix changes documented behaviour, a recorded format or a public API, that is the
   product owner's decision. Still recommend the whole fix and the answer you would give, then state the question.

