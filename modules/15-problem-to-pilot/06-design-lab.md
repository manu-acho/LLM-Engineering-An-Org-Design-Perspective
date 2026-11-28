# Lesson 15.6: Complete a defensible service decision

[Download the matching notebook](/downloads/15-06-design-lab.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Research chapter](../../reference/research/04-implementation.md)

## What you'll learn and why it matters

Make a reasoned decision to proceed, narrow or stop the pilot. Use the difficult cases and an explicit comparison to explain what the available evidence supports.

## Business context: Harbour

Harbour can decide to proceed with a narrow pilot, ask for changes or stop. Work through a case likely to expose the weak point before writing that decision down. Separate evidence that the code prepares a correct brief from evidence that advisers can use it to resolve cases more effectively.

Defend a pilot plan that includes finance, operations and customer-service acceptance.

[Company and supply-chain context](../../HARBOUR.md) · [Module 15 business situation](../../reference/harbour-learning-journey.md#module-15)

## Prepare the decision record

The fictional Harbour case is an opportunity to connect an executable pattern with the organisation around it. The technical walkthrough supplies the mechanism. This exercise asks what contribution should be accepted, by whom and under which conditions.

Write a one-page decision record with a stated population and exclusions, the proposed contribution, authoritative sources, the people or services involved, acceptance conditions, refusal conditions, recovery and a comparison against an alternative. Keep unsupported assumptions visible. Do not fill a missing business rule by quietly turning a convenient software default into policy.

## Work the difficult case first

Add an acceptance example with equal quantities but a damaged box. Identify which missing input and policy rule are needed before the pilot can handle that case.

Before running a variation, predict the result and its business implication. An exception is not necessarily a defect: denying a forbidden read or rejecting a stale approval can be the intended behaviour. Explain which distinction matters in this case.

**Worked reasoning.** Quantity comparison cannot recognise condition or contractual remedy. The pilot needs an explicit damage report, supporting evidence and an agreed review route. Expanding the schema and examples changes scope; changing a prompt alone would hide that change. Keep damaged-goods cases outside automated handling until the revised specification is tested.

## Separate the technical claim from the service claim

The three routes are review, deny and needs_evidence. matches is true for the supplied examples. Agreement between quantities produces compare_policy rather than automatic closure. This deliberately avoids using numerical agreement as sufficient evidence that the customer problem is resolved.

The code checks support that local claim under the supplied fictional inputs. A service-level claim needs a defined comparison population, an observation period, a reference process and evidence about the surrounding work. Record failed and referred cases as well as successful ones. Omitting them can change both the denominator and the apparent benefit.

## Worked choice among alternatives

An intake form, a record-comparison script or a better source feed may solve the first problem without generation. A coding agent can help implement the agreed slice, but its proposed code must face the same acceptance cases and review as manually written code.

A defensible decision can retain the simpler alternative, narrow the contribution, request more evidence or authorise a bounded pilot. It need not select the most technically elaborate arrangement. The reason should connect observed difficulties with an intervention that can plausibly address them.

## Check the completed explanation

A strong response defines unfamiliar terms, names the relevant owner rather than a vague human-in-the-loop, explains what the code establishes and identifies at least one rival explanation for a favourable result. It should also state what new evidence could change the decision. The linked research chapter supplies the theoretical argument and scholarly references; the case here is an application, not a finding from that literature.

## Practical activity: Define a pilot comparison with exclusions and receiving capacity.


### Predict and follow the values

Should excluded cases disappear from the service assessment?

```python
pilot={"included":"north quantity cases","excluded":["unverified identity","mixed units"],"comparison":["manual","record view","assisted brief"],"owner":"operations"}
print(pilot)
```

Read the included and excluded cases together. A north quantity case with mixed units falls outside the pilot even though its region and general topic match. Now read the three comparison routes. Which route lets you discover whether easier record access alone accounts for most of the benefit?

### Complete the exercise

**Worked answer.** No. Their frequency and handling burden remain part of the operating picture.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Write a proceed, narrow or stop recommendation when drafts are faster but review capacity is unchanged and two exclusions are frequent.

Record your answer before checking the solution.

### Worked solution for the new case

Narrow or defer the pilot while accounting for those exclusions and the receiving limit. Test accepted volume against review capacity and compare total resolution with the baseline.

## What to remember

The code can prepare a valid brief on selected cases while leaving the value of the operating design open. Excluded and referred work still creates demand.

## What this means for the business process

Agree when the review team can accept the proposed volume, and record excluded cases and where they go. Compare resolution and rework with the current process before extending the pilot.

For the research behind this design choice, read [Benefits need a population and a comparison](../../reference/research/04-implementation.md#benefits-need-a-population-and-a-comparison).

## Next lesson

Module 16 gives the pilot an operating record, starting with how to identify a run and the instructions it used. [Lesson 16.1: Agent harnesses and operational evidence](../16-harness-and-evidence/01-concepts.md).
