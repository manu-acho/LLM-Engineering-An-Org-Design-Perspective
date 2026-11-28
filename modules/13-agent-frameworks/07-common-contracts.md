# Lesson 13.7: Write an adapter that preserves uncertainty

[Download the matching notebook](/downloads/13-07-common-contracts.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Next module](../14-agent-integration/README.md)

## What you'll learn and why it matters

Check whether an adapter preserves both a record's uncertainty and the current worker's right to finish. This shows what can be lost when systems translate state.

## Business context: Harbour

A lease gives a worker a temporary claim to a job. If the claim expires, another worker can take it. An adapter must translate that status without giving the old worker a new right to finish, just as it must preserve the difference between an unknown and a confirmed quantity. Check both meanings at the boundary.

Test a contribution adapter without turning one team’s tentative claim into another team’s confirmed fact.

[Company and supply-chain context](../../HARBOUR.md) · [Module 13 business situation](../../reference/harbour-learning-journey.md#module-13)

## A common shape needs explicit meanings

One runtime returns an object with `output`; another exposes a last message. The application can adapt both into one result record. The dangerous shortcut is to label every non-empty text result `done`. An adapter should preserve what is actually known.

This dependency-free exercise uses invented runtime responses. It tests the application contract, not either framework. The local plain-Python and LangGraph invocation paths are examined in Lesson 13.5.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Contribution:
    task_id: str
    input_revision: int
    status: str
    text: str
    output_id: str | None

def adapt(task_id, revision, response):
    text = response.get("output", "")
    error = response.get("error")
    if error:
        return Contribution(task_id, revision, "failed", str(error), None)
    if not isinstance(text, str) or not text.strip():
        return Contribution(task_id, revision, "invalid", "No text contribution", None)
    return Contribution(task_id, revision, "reported_done", text, response.get("output_id"))

def accept(contribution, current_revision, inspected_output_ids):
    if contribution.status != "reported_done":
        return "not_ready"
    if contribution.input_revision != current_revision:
        return "needs_revision"
    if contribution.output_id not in inspected_output_ids:
        return "awaiting_validation"
    return "eligible_for_business_acceptance"

draft = adapt("T-17", 1, {"output": "Translation complete", "output_id": "file:v1"})
assert accept(draft, 1, set()) == "awaiting_validation"
assert accept(draft, 2, {"file:v1"}) == "needs_revision"
assert accept(draft, 1, {"file:v1"}) == "eligible_for_business_acceptance"
```

`frozen=True` prevents reassignment of dataclass fields through ordinary attribute assignment. It is not an authentication mechanism. The caller still needs trusted work identity and revision information. The set of inspected output IDs is supplied by the example, not established by the adapter.

The acceptance function stops short of accepting business quality. An inspected file may exist and still contain a poor translation. A later check must apply the agreed criteria. Preserving this intermediate state prevents a storage observation from becoming a stronger claim.

## Follow a lease and an old worker

If a worker crashes after claiming a task, a lease can eventually let another worker take it. The returning old worker must not overwrite the new owner's result. A monotonically changing claim token or version can make its stale update fail. Timeout by itself does not revoke the old process's ability to write.

The SQLite conditional update in Lesson 13.2 demonstrates expected-state checking. Extend that idea with claim identity when ownership can move. Do not infer that write-ahead logging, a busy timeout or a common database automatically creates the right business transition rule.

## Contract tests should reveal lost meaning

Test an empty result, explicit error, stale input revision, missing output and an inspected but unaccepted artefact. These cases examine actual boundaries. A test merely repeating the adapter's happy-path field mapping adds little confidence.

**Worked extension:** Add a separate `accepted_by` record with decision, task revision and criteria version. Explain why that record belongs to a receiving actor or service, rather than being filled automatically by whichever worker produced the text. The contract now carries work across an organisational boundary instead of hiding that boundary behind a successful function return.

## Read the organisational connection

An adapter that replaces unknown with a definite value changes the basis of later choices. The research chapter explains [decision premises](../../reference/research/03-decisions.md#decision-premises).

## Practical activity: Build a small adapter that refuses an unknown status.


### Predict and follow the values

What value should remain when a pending payload has no result?

```python
def normalise(payload):
    if payload["state"] not in {"pending","complete"}:
        raise ValueError("Unknown state")
    return {"status":payload["state"],"value":payload.get("value")}
print(normalise({"state":"pending"}))
assert normalise({"state":"pending"})["value"] is None
```

The small normalising function checks the incoming state against two allowed values before constructing its output. For a pending message without a value, `.get` returns `None`. An unknown state takes the error branch instead. Try tracing “pending” and a misspelled state. Which one should a receiving team treat as a valid wait?

### Complete the exercise

**Worked answer.** None preserves absence. It should not become an invented success or a zero-valued result.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

### Programming practice

Write adapt_pending(payload) preserving a missing result as None.

Start with the placeholder in the notebook, then compare with this worked solution. The contrasting checks are part of understanding the contract.

```python
def adapt_pending(payload):
    return {"status":payload["state"],"value":payload.get("value")}

assert adapt_pending({"state":"pending"}) == {"status":"pending","value":None}
assert adapt_pending({"state":"complete","value":0})["value"] == 0
```

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

An adapter turns a missing count into zero and accepts an expired worker's reply. Write one check for each defect.

Record your answer before checking the solution.

### Worked solution for the new case

Check that absence survives translation, and validate the current lease or claim before accepting output. Either failure should block the affected contribution.

## What to remember

A common shape can hide a difference in meaning. A reported quantity remains a report, and an expired claim no longer gives its former worker permission to complete the job.

## What this means for the business process

Put both rules in the agreement between systems and test them at the boundary. A translation that drops either can change the premise for a remedy or create conflicting claims to the same work.

For the research behind this design choice, read [Worked design: a quantity agreement](../../reference/research/07-infrastructure-and-standards.md#worked-design-a-quantity-agreement).

## Next lesson

Module 14 adds a standard way to discover and request a capability. You will carry forward the distinction between connecting to it and being allowed to use it. [Lesson 14.1: MCP connects capabilities, not business authority](../14-agent-integration/01-concepts.md).
