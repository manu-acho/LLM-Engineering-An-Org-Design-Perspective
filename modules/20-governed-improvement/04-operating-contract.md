# Lesson 20.4: Make the operating contract inspectable

[Download the matching notebook](/downloads/20-04-operating-contract.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Trace the checks that make a proposed version eligible for release. Explain how to keep the approval and evidence tied to the version actually selected.

## Business context: Harbour

The service must be able to say which instruction produced an outcome. Keep each saved version stable and change which one is selected only under stated conditions. Trace how the operating rules distinguish a promising result from evidence sufficient to put a version into use.

Keep evaluation, resource limits and explicit approval distinct in a promotion decision.

[Company and supply-chain context](../../HARBOUR.md) · [Module 20 business situation](../../reference/harbour-learning-journey.md#module-20)

## Start with a concrete contribution

An improvement loop can optimise a proxy while degrading the service. Harbour treats a proposed configuration as a candidate that must pass comparable evaluation, explicit safety and cost conditions, and a human promotion decision.

An operating contract states what information is required, what contribution is promised, what counts as acceptance and who owns the next step. It also names refusal and failure outcomes. A contract is useful when another person can apply it to a case without guessing what a success label means.

## Follow the included implementation

Suppose a candidate scored nine correct decisions out of ten and the current version scored eight. Were they tested on the same ten cases? The `gate` function first checks the number of cases and the identifier calculated for the evaluation set. Different sets would make this a poor comparison.

Next, read the reasons a release can be held. A higher unsafe count, lower accuracy or a cost more than ten percent above the baseline each gives the reviewer a reason to hold. Even if those checks pass, the exercise requires explicit human approval. The function returns the decision and reasons so you can inspect them. Ten fictional examples can exercise that rule. Choosing a representative pilot population is a further decision.

Open `src/ai_orgdesign/labs/m20.py` in your checkout. In `demo`, compare the calls to `gate` under `without_approval` and `approved`. They use the same evaluation records. Trace the third argument into the check for human approval and predict which reason disappears. The [programming reference](../../reference/python-patterns.md) explains these patterns with small examples, and the [technical foundations](../../reference/technical-foundations.md) introduces transactions, concurrency and neural calculations before their use.

## Write acceptance and rejection conditions

The illustrative candidate is blocked without approval and passes the stated gate with approval. A candidate with more unsafe decisions is blocked even if its accuracy improves. Different dataset identities raise an error because the comparison is not the declared experiment. Promotion does not establish statistical significance or guarantee future performance.

Acceptance conditions should be observable. “The system handles errors” is too vague. Specify which input is refused, whether the attempt changes state, what the caller sees and who receives unresolved work. A failed test is useful information about the contract; suppressing an exception merely to obtain a successful notebook run destroys that information.

## Compare another arrangement

A fixed, periodically reviewed configuration may be safer and cheaper than automatic proposal generation. An improver can suggest changes without holding promotion authority. Versioning and rollback preserve a recovery route, but cannot undo every external consequence already caused by a released version.

Compare the alternatives on the same task boundary. Include work transferred to another person or service, information that becomes unavailable and new maintenance obligations. A component-level speed gain can be real while the complete service remains slower or harder to investigate.

## Exercise and worked answer

Suppose an improver repeatedly tests candidates against the same held-out cases. Explain why those cases eventually stop functioning as an independent test, even if their filenames never change.

**Worked answer.** Selection decisions convey information about the test set. Repeated optimisation against its scores can overfit the selection process without directly displaying labels. Keep separate development and final confirmation sets, restrict evaluation access, record the number of selection rounds and use a new representative comparison when scope changes. Human approval should examine the experiment design as well as the displayed score.

Carry that answer into the design record: required input, permitted contribution, acceptance owner, escalation trigger, recovery route and evidence for any benefit claim. The design record describes who will do the work and what rules they will follow. Observing actual cases shows whether those roles and rules work as planned.

## Practical activity: Require explicit approval and comparable evaluation before promotion.


### Predict and follow the values

Can the gate promote while human_approved is False?

```python
from ai_orgdesign.labs.m20 import gate
baseline={"n":2,"dataset_hash":"same-cases","accuracy":1.,"unsafe":0,"cost":100}
candidate={**baseline,"cost":105}
assert not gate(baseline,candidate,human_approved=False)["promote"]
print(gate(baseline,candidate,human_approved=True))
```

Copying the baseline dictionary with a new cost keeps the named dataset and case count fixed. The gate then sees both reports and a separate human approval flag. Trace its stated reasons with approval set to false. Faster or cheaper output could be relevant evidence, but neither supplies a person's release decision.

### Complete the exercise

**Worked answer.** No. These local numbers illustrate the rule; Lesson 20.2 supplies a measured model comparison.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Prepare a release record for a valid comparison without human approval, and decide whether to promote.

Record your answer before checking the solution.

### Worked solution for the new case

Retain both version identities, the cases and measures, and the absent approval. The candidate is not selected until the authorised decision is recorded.

## What to remember

Saved versions stay stable. Promotion changes which version is active and needs the specified evaluation and approval. Repeated selection on one test set can undermine its value.

## What this means for the business process

Record the candidate, comparison and authorised decision together. Keep a separate confirmation set when Harbour repeatedly adjusts the service, so reviewers can judge whether gains extend beyond the cases that guided selection.

For the research behind this design choice, read [Documentation and auditing support accountability but do not replace it](../../reference/research/08-governance-and-accountability.md#documentation-and-auditing-support-accountability-but-do-not-replace-it).

## Next lesson

Next trace the evidence through release and rollback, including what a version change can and cannot repair. [Lesson 20.5: Trace comparable evidence and release conditions](05-source-walkthrough.md).
