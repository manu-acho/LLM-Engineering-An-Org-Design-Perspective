# Lesson 17.4: Make the operating contract inspectable

[Download the matching notebook](/downloads/17-04-operating-contract.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Specify when a worker may claim or finish a job and when a queue estimate is appropriate. This lets Harbour check how the service behaves under load and interruption.

## Business context: Harbour

A job can be waiting, claimed or finished; those states have different consequences for the next worker. An operating contract specifies who can change a state and under what conditions. Read the example for when work can be claimed again and what prevents two results being accepted for one claim.

Use a job lease to inspect temporary ownership and reject an expired worker.

[Company and supply-chain context](../../HARBOUR.md) · [Module 17 business situation](../../reference/harbour-learning-journey.md#module-17)

## Start with a concrete contribution

Preparing more cases per minute can overload the people who accept or investigate them. Harbour therefore examines technical concurrency and human review capacity together, while preserving ownership when workers fail or become slow.

An operating contract states what information is required, what contribution is promised, what counts as acceptance and who owns the next step. It also names refusal and failure outcomes. A contract is useful when another person can apply it to a case without guessing what a success label means.

## Follow the included implementation

Imagine two places at a workbench. If both are occupied, the next job waits for a place. In Python, a **semaphore** provides those places. The lab function `bounded_work` runs tasks that can pause while another task proceeds. Each task takes a place, adds one to the active count and waits briefly to imitate work. A `finally` block subtracts one even if the task encounters a problem. `gather` returns the results in the order the tasks were supplied, which may differ from the order in which they finished.

The separate exercise records jobs in a local SQLite database. A worker claims a job by changing its record, but the database applies the change only if the job is still available. Another worker can reclaim it when the lease runs out. The `finish` operation checks both the current owner and the expiry time before accepting a result. The test supplies the clock values so the same example can be repeated without waiting.

Open `src/ai_orgdesign/labs/m17.py` in your checkout. In `demo`, compare the two calls to `store.claim` for worker B. Read the supplied times, 5 and 11, against worker A’s ten-second claim. Predict which call can take over the job. The [programming reference](../../reference/python-patterns.md) explains these patterns with small examples, and the [technical foundations](../../reference/technical-foundations.md) introduces transactions, concurrency and neural calculations before their use.

## Write acceptance and rejection conditions

At concurrency two, the peak counter never exceeds two. The first worker can claim job-1 at time zero; a second cannot claim it at time five, but can reclaim it at eleven after a ten-second lease. A former owner cannot finish after the transfer. These are local ownership tests, not a benchmark of distributed throughput.

Acceptance conditions should be observable. “The system handles errors” is too vague. Specify which input is refused, whether the attempt changes state, what the caller sees and who receives unresolved work. A failed test is useful information about the contract; suppressing an exception merely to obtain a successful notebook run destroys that information.

## Compare another arrangement

A serial queue is easier to reason about and may be adequate at low volume. More concurrency can hide waiting but adds contention and ordering problems. Distributed brokers and worker pools introduce acknowledgements, redelivery and operational responsibilities that an in-process semaphore does not supply.

Compare the alternatives on the same task boundary. Include work transferred to another person or service, information that becomes unavailable and new maintenance obligations. A component-level speed gain can be real while the complete service remains slower or harder to investigate.

## Exercise and worked answer

Assume thirty cases per hour enter review and reviewers can finish twenty per hour. What changes if agent preparation becomes twice as fast? How should a lease handle an external action completed just before a worker fails?

**Worked answer.** The review backlog grows by ten cases each hour under the stated steady rates. Faster preparation does not increase review capacity and may expose the bottleneck sooner. A lease alone cannot establish whether an external action happened. Use a stable command identity, the external service's idempotency facilities where available, and reconciliation before retrying an uncertain action.

Carry that answer into the design record: required input, permitted contribution, acceptance owner, escalation trigger, recovery route and evidence for any benefit claim. The design record describes who will do the work and what rules they will follow. Observing actual cases shows whether those roles and rules work as planned.

## Practical activity: Check whether a stable-flow calculation is applicable.


### Predict and follow the values

What is average work under these declared stable-flow assumptions?

```python
throughput_per_hour=20
average_hours=.5
average_work=throughput_per_hour*average_hours
print("Stable-flow illustrative work:",average_work)
```

Multiply a stable completion rate of twenty cases per hour by half an hour spent in the system. The hours cancel, leaving an average of ten cases in the system. Compare that with the growing backlog in Lesson 17.1. Which assumption about flow would you need to check before using the average in a staffing decision?

### Complete the exercise

**Worked answer.** Ten cases. This calculation does not describe the separate example with a continually growing backlog.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

### Programming practice

Write growth(arrivals, completions, hours) for the stated constant-rate illustration.

Start with the placeholder in the notebook, then compare with this worked solution. The contrasting checks are part of understanding the contract.

```python
def growth(arrivals, completions, hours):
    return (arrivals-completions)*hours

assert growth(30,20,3) == 30
assert growth(20,20,3) == 0
```

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Choose a test for a worker who crashes after claiming a job. Specify what you need to observe before declaring recovery.

Record your answer before checking the solution.

### Worked solution for the new case

The job becomes claimable after the lease expires, a new owner can claim it, and the old owner cannot finish. Check external effects separately before retrying them.

## What to remember

A concurrency limit controls active tasks. A lease protects temporary ownership. Stable-flow calculations require conditions that a growing backlog does not meet.

## What this means for the business process

Write acceptance conditions for a busy queue and a stalled worker. Require the service to show waiting and claim state so the receiving team can distinguish ordinary delay from work needing intervention.

For the research behind this design choice, read [Mechanisms and conditions](../../reference/research/02-coordination.md#mechanisms-and-conditions).

## Next lesson

Next exercise the former owner's late completion and inspect how the current claim protects the recorded result. [Lesson 17.5: Inspect ownership, waiting and completion](05-source-walkthrough.md).
