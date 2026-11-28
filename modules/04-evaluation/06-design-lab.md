# Lesson 4.6: Decide whether a measured improvement changes the organisation

[Download the matching notebook](/downloads/04-06-design-lab.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Next module](../05-rag/README.md)

## What you'll learn and why it matters

Judge whether a measured gain changes the complete service. Account for work moved to another team and for other changes that could explain the result.

## Business context: Harbour

An assistant can reduce the time to draft a note without reducing the time to resolve a claim. Measure from the customer's first report through the actual resolution and see where the saved time went. A before-and-after comparison can also reflect changes in case mix or staffing. Use those possibilities to decide what evidence a pilot would need.

Decide whether the evidence supports a bounded pilot, further investigation or no change.

[Company and supply-chain context](../../HARBOUR.md) · [Module 4 business situation](../../reference/harbour-learning-journey.md#module-4)

## Put the entire case into the measurement

**Fictional comparison.** Harbour evaluates two drafting systems on 100 comparable delivery complaints. Both reduce drafting time. System A is cheaper per request; System B preserves qualifications more consistently. The decision concerns completed work, so the team records effort after generation as well.

| Per-case measure | Existing process | System A | System B |
|---|---|---|---|
| Preparation | 10 minutes | 3 minutes | 4 minutes |
| Review | 2 minutes | 6 minutes | 3 minutes |
| Expected rework effort | 1 minute | 3 minutes | 1 minute |
| Total recorded effort | 13 minutes | 12 minutes | 8 minutes |

These are illustrative averages, not empirical findings. A's seven-minute preparation gain becomes a one-minute total gain. B saves five minutes despite generating more slowly. Compare software cost against those complete effort differences.

## Explain why local metrics can conflict

The account manager's preparation target rewards submitting quickly. Operations needs usable evidence. Finance needs a justified remedy. Each role can meet its local target while the case moves poorly across the process. The decision-premise lens explains how a measure directs attention and behaviour, rather than simply describing it afterwards.

Harbour therefore uses a small set of connected measures: supported draft, accepted handoff, total effort, elapsed resolution and harmful error. It retains the local measures for diagnosis. The aim is not one universal score in which consequential failures can be hidden by many quick successes.

## Hold alternative explanations open

During the pilot, Harbour also introduces a clearer intake form. That may explain some of the gain. A three-way comparison can help: existing process, improved intake alone, and improved intake plus system B. Where assignment is not random, document differences in case difficulty, staff experience and workload. A before/after average alone cannot isolate the model's contribution.

Suppose the improved form saves four minutes and the model adds one more. The business case should recognise both contributions. This does not make the model useless. It establishes a smaller, better-supported claim about its incremental value.

## Check fit among the design elements

The [organisation design review](../../reference/research/01-organisation-design.md) describes interdependent configurations. Better source access, reviewer skill, workload and incentives can complement a referenced draft. They can also be inconsistent: rewarding submission count while expecting careful evidence checking gives staff competing signals.

There may be more than one coherent design. A central specialist pool can support rare, difficult cases. Trained frontline resolution can support a standardised population. This is the practical significance of **equifinality**: different configurations can produce an appropriate result under different conditions. It does not imply that every arrangement is equally good.

## Reach a decision with explicit conditions

Harbour chooses system B for the defined population, keeps human authorisation for remedies and retains the improved intake form. It postpones expansion to urgent and ambiguous cases until those groups have their own evaluation. The service owner reviews unsupported claims and effort by role weekly during stabilisation.

A scale decision requires both technical quality and an operating arrangement. If B generates twice as many drafts but finance cannot review them, capacity becomes the binding constraint. In that case a scope limit or a different division of work may be preferable to another model upgrade.

**Exercise with a worked response:** Suppose B saves five staff minutes per case but resolution still takes two days. Can the pilot claim improved customer responsiveness? It can claim the measured effort reduction under its comparison assumptions. To claim responsiveness, it needs evidence of changed elapsed time or another defined customer outcome. The next redesign should investigate waiting and dependencies, using the [coordination review](../../reference/research/02-coordination.md).

## Read the organisational connection

The effect of a measured improvement depends on information, capacity, roles and incentives around it. The research chapter explains [fit among design choices](../../reference/research/01-organisation-design.md#fit-is-a-relationship-among-choices).

## Practical activity: Make a release decision conditional on more than a mean score.


### Predict and follow the values

Does passing the three local cases establish a real business benefit?

```python
decision = {"technical_cases_checked":3,"business_outcome_observed":False,"release_scope":"learning only"}
print(decision)
assert not decision["business_outcome_observed"]
```

In the code block that assigns `decision`, compare `technical_cases_checked` with `business_outcome_observed`. Three cases were checked, the business outcome flag is false, and the recorded scope is learning. The assertion checks the flag that the author supplied. It performs no measurement. Name one observation from real review work you would want before changing the release scope.

### Complete the exercise

**Worked answer.** No. An outcome comparison needs observations of the complete work, including failures and review effort.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Draft time improves during a period when the team also adds a reviewer. Write two plausible explanations and one way to distinguish them.

Record your answer before checking the solution.

### Worked solution for the new case

The assistant may reduce preparation. Added review capacity may reduce delay. Compare preparation and queue times separately on similar cases and account for the staffing change.

## What to remember

Faster drafting can coexist with unchanged or slower resolution. A before-and-after difference can also reflect staffing or a different mix of cases.

## What this means for the business process

Follow the same types of dispute from report to resolution, including referrals and rework. Compare against the current process and record other changes during the pilot before attributing a gain to AI.

For the research behind this design choice, read [Capability, configuration, practice and outcome](../../reference/research/04-implementation.md#capability-configuration-practice-and-outcome).

## Next lesson

Module 5 asks how the assistant finds the evidence it needs. That makes source selection another part of the service you can evaluate. [Lesson 5.1: How an assistant finds organisational knowledge](../05-rag/01-concepts.md).
