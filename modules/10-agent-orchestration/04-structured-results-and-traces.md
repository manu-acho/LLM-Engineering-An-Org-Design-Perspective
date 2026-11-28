# Lesson 10.4: Structure the contribution and read the execution trace

[Download the matching notebook](/downloads/10-04-structured-results-and-traces.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Next: run a small SDK application](05-source-walkthrough.md)

## What you'll learn and why it matters

Read the structure of a specialist result and follow it through an execution trace. Learn which events show that it was returned, checked or accepted.

## Business context: Harbour

A free-text specialist report may hide the source number inside a sentence. A structured result gives the source and the claim named places. A trace records events such as a call, a returned result and a check. Follow one contribution through the trace to see whether it was returned, checked and accepted.

Design a contract that preserves meaning and uncertainty when components exchange data.

[Company and supply-chain context](../../HARBOUR.md) · [Module 10 business situation](../../reference/harbour-learning-journey.md#module-10)

## A paragraph is difficult to combine reliably

Two specialists return advice. One writes “probably ready”; the other supplies a long policy explanation. A coordinator cannot safely treat those as equivalent approval records. A structured contract separates contribution, evidence, uncertainty and status.

```python
from pydantic import BaseModel, Field

class EvidenceContribution(BaseModel):
    case_id: str
    source_ids: list[str] = Field(min_length=1)
    finding: str
    missing_information: list[str]
    ready_for_review: bool
```

This example needs `pydantic`. The type declaration lets a validator check expected fields and values under its configuration. `min_length=1` requires at least one source ID. A fabricated source can still satisfy it. The application must check that IDs refer to permitted records and that the finding is supported.

## Separate shape, evidence and authority

Imagine a specialist returns H-17, a quantity of ten and a source ID in the required fields. The receiving program can read the record, so the **shape** check passes. Open the cited source. If it says twelve, the **evidence** check fails. Even if it says ten, someone still has to establish who can authorise a credit. That is the **authority** check. Each check answers a different question about the same contribution.

A guardrail's position matters. An output check after an agent run can reject a final answer. It cannot undo an earlier tool effect. A tool boundary can check arguments and permission before a change. A human review interrupt can request a decision. These mechanisms have different timing and evidence.

## Read a trace as a chain of events

An illustrative trace contains: coordinator started, order specialist called, policy specialist called, policy lookup failed, order result returned, draft withheld, incomplete outcome returned. The failure policy is visible because the coordinator did not silently convert one successful branch into a complete case.

Trace events should retain a run ID, parent relationship, operation name, status and timing. Store sensitive inputs only when needed and appropriately protected. Business records may additionally need case identity, proposal revision, approval and acknowledged effect. A technical trace and a business record can refer to the same run while serving different purposes.

## Concurrency has more than a happy path

If a branch fails, decide whether the whole group stops, remaining work continues or a partial result is returned. Cancellation is cooperative in asynchronous programs. A request to cancel does not establish that an external system received nothing. A branch that sends email is different from a branch that only reads policy.

For independent reads, an all-required policy can collect results and withhold the draft if any required source fails. For optional enrichment, a partial result may be appropriate. Name that distinction in the task contract before implementing `gather`.

**Worked check:** A trace shows that both specialists returned results, and the final Pydantic object validates. Is the recommendation verified? No. Inspect returned evidence, support and decision conditions. The trace establishes an execution path; the schema establishes representation. Neither alone establishes the truth of the business conclusion.

## Read the organisational connection

An execution trace records selected events without showing every judgement or off-system contribution. The research chapter explains [the limits of logs](../../reference/research/05-routines.md#what-logs-can-show).

## Practical activity: Reject well-shaped content that cites an invented source.


### Predict and follow the values

Is schema validation alone sufficient for factual support?

```python
from ai_orgdesign.investigation import validate_specialist
from ai_orgdesign.case_data import get_case
case=get_case()
try:
    validate_specialist({"case_id":"H-17","findings":["Claim"],"sources":["invented"],"unresolved":["receipt"]},case,case["source_ids"])
except ValueError:
    print("Unsupported source rejected")
else:
    raise AssertionError("Unsupported contribution accepted")
```

The candidate result uses the correct case ID but gives “invented” as its source. The validator receives the case and its allowed source IDs alongside the candidate. Track the invented value to the exception. If you repaired only the spelling of a field name, the evidence problem would still remain.

### Complete the exercise

**Worked answer.** No. This second check rejects unsupported source membership; it still cannot prove every sentence follows from an allowed source.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Sketch three trace entries for a contribution that arrived and passed a format check but failed an evidence check.

Record your answer before checking the solution.

### Worked solution for the new case

The events are contribution returned, format accepted, and evidence refused with reason and case identifier. Nothing in this sequence records acceptance of the work.

## What to remember

Named fields make a contribution easier to combine. A trace records selected events. Field shape, evidence support and authority remain separate checks.

## What this means for the business process

Record each status with a case identifier, and expose the gap between a returned output and an accepted handoff. Check the receiver's record before using the trace to claim that business ownership changed.

For the research behind this design choice, read [What logs can show](../../reference/research/05-routines.md#what-logs-can-show).

## Next lesson

The next workshop applies the shape and evidence checks to two actual specialist contributions before accepting the combined brief. [Lesson 10.5: Separate schema checks from evidence support](05-source-walkthrough.md).
