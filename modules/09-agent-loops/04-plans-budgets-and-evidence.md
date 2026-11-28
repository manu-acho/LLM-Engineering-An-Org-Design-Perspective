# Lesson 9.4: Turn a plan into a bounded investigation

[Download the matching notebook](/downloads/09-04-plans-budgets-and-evidence.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Next: inspect the digital twin](05-source-walkthrough.md)

## What you'll learn and why it matters

Define when an investigation has enough evidence and set limits on how long it can continue. This helps Harbour bound cost without hiding incomplete work.

## Business context: Harbour

A plan might say to check dispatch, then ask the carrier if the first check leaves a gap. Define the evidence required to finish, as well as limits on attempts, time or spending. A budget is a limit on one of those resources. The application can stop the loop because a limit was reached while the investigation itself remains incomplete.

Inspect ceilings on rounds and tool calls as local execution boundaries rather than a service guarantee.

[Company and supply-chain context](../../HARBOUR.md) · [Module 9 business situation](../../reference/harbour-learning-journey.md#module-9)

## A plan changes the next question

An assistant investigating a disputed delivery might propose: find the order, compare quantities, obtain policy, then draft a response. A fixed application can encode those steps directly. A model-selected loop becomes useful when the next evidence need depends on what was found. A missing receipt might require clarification before policy lookup is meaningful.

The assistant writes “check the carrier receipt” on its list. At that point, what does the adviser have? A proposed step. A log entry showing that the lookup ran adds evidence of execution. Open the returned record and check the shipment number and receipt status. Only that last check tells the adviser whether the lookup answered the question about this delivery.

## Specify completion before launching the loop

For Harbour's read-only investigation, completion means an identified order, current permitted policy, a clear account of agreement or conflict and a referenced draft. “The model stopped requesting tools” is a runtime termination condition, not the complete business criterion.

Possible terminal states include `draft_ready`, `missing_evidence`, `scope_denied`, `budget_exhausted` and `service_failure`. These states tell the next actor what remains. Treating all of them as one final answer string makes unresolved work harder to identify.

## Use more than one budget

A turn limit bounds model iterations. A tool-call limit bounds proposed operations. A time limit bounds waiting. A spending limit bounds a resource exposure. One turn containing five tool calls consumes those budgets differently from five turns containing one call each.

Suppose an investigation allows four model turns, six reads and 30 seconds. The first turn requests three reads; one takes 25 seconds. The second turn has less than five seconds left, even though most turns remain. An application needs to check the remaining deadline before starting another operation, rather than resetting the full timeout at every step.

## Design for partial information

If the order record arrives but policy is unavailable, a useful result can state the factual discrepancy while refusing to infer a remedy. This is a partial evidence product with a visible boundary. It is different from silently omitting policy and returning a normal-looking recommendation.

Keep source version, operation identity, result status and observation time with each result. A value such as `2` without its source can mean reported shortage, verified shortage or a model calculation. A more explicit record supports later checking:

```python
observation = {
    "operation_id": "read-17-1",
    "source_id": "order-17:v3",
    "status": "found",
    "claim_type": "customer_reported_difference",
    "value": 2,
}
assert observation["claim_type"] != "verified_shortage"
```

## Compare a loop with a form

If every request contains an order ID and always needs the same two records, a fixed lookup-and-draft route may be clearer. If users describe uncertain situations and the next useful evidence varies, model selection may reduce rigid branching. The comparison should use the same completion criteria, sources and cases.

**Worked failure:** A model repeatedly requests an unavailable source and exhausts its budget. The application should retain the evidence already gathered, expose the unresolved source and assign a next owner. Increasing the budget is appropriate only if more permitted work could reasonably change the result. Persistence cannot create a source that the organisation has not made available.

The [coordination review](../../reference/research/02-coordination.md) helps distinguish a missing contribution from a scheduling problem. The loop's next step and the organisation's next responsibility must connect.

## Read the organisational connection

Budgets and stopping rules structure search without proving that the first acceptable answer is adequate. The research chapter explains [bounded rationality](../../reference/research/03-decisions.md#bounded-rationality).

## Practical activity: Track the difference between a planned and completed step.


### Predict and follow the values

How many steps have completion evidence here?

```python
steps = [{"activity":"read case","state":"completed","receipt":"case-H-17"},{"activity":"verify receipt","state":"planned","receipt":None}]
completed = [step["activity"] for step in steps if step["state"] == "completed"]
print(completed)
```

In the list named `steps`, compare “read case” with “verify receipt”. Which one has both a completed state and a receipt? A completed read has a receipt. The planned receipt check has none. Inspect the status and the evidence of execution separately. If someone writes “completed” in a plan without attaching a result, what would you still need before using that step to support a customer update?

### Complete the exercise

**Worked answer.** One. A written plan for receipt verification is not a verified delivery.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Give the investigation two remaining reads and specify a usable stopping condition before either is attempted.

Record your answer before checking the solution.

### Worked solution for the new case

Stop when the required sources are available and ambiguities are stated. If the two reads end without enough evidence, return a brief marked incomplete and name the next operator.

## What to remember

A plan chooses what to check next. A completion condition says what must be known. A budget limits steps, time or cost and can end a run that remains unresolved.

## What this means for the business process

Put a service limit beside an evidence requirement, and send unresolved cases to a named owner when the limit is reached. This preserves the agent's usefulness under limited time and information without promising a conclusion it cannot support.

For the research behind this design choice, read [Bounded rationality](../../reference/research/03-decisions.md#bounded-rationality).

## Next lesson

Next test those limits against repeated calls that can evade a simple duplicate check. [Lesson 9.5: Test repeated calls and independent stopping limits](05-source-walkthrough.md).
