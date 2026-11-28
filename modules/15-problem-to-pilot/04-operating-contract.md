# Lesson 15.4: Make the operating contract inspectable

[Download the matching notebook](/downloads/15-04-operating-contract.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Read what a pilot accepts, returns and refuses, and trace a difficult input through those rules. This gives Harbour a concrete agreement for using generated code in the service.

## Business context: Harbour

An operating contract sets out what the service accepts, what it returns and who acts on it. Read the example for the rules that separate a usable brief from one that must be returned for correction. Trace a discrepancy case with a missing source through the rules instead of relying on the draft's fluency.

Choose the smallest service slice that can test the proposed contribution.

[Company and supply-chain context](../../HARBOUR.md) · [Module 15 business situation](../../reference/harbour-learning-journey.md#module-15)

## Start with a concrete contribution

Harbour wants to reduce the effort of investigating delivery discrepancies. That is a business problem, not yet a requirement for an agent. A useful pilot tests a bounded contribution against an explicit alternative and preserves the case owner's ability to investigate exceptions.

An operating contract states what information is required, what contribution is promised, what counts as acceptance and who owns the next step. It also names refusal and failure outcomes. A contract is useful when another person can apply it to a case without guessing what a success label means.

## Follow the included implementation

Should a north adviser get a result about a south case simply because its quantities match? Write the expected outcome before running the code. The function `route` checks region first, so a caller outside the permitted scope never reaches the quantity comparison. For a permitted case it checks the evidence and compares the quantities.

The three entries in `REQUIREMENTS` give the expected responses and owners. The demonstration runs the actual cases and compares the results with those expectations. It also calculates a **hash**, a short identifier derived from the input data. Use that identifier to tell whether two runs used the same examples. Deciding whether those examples cover the pilot still takes judgement.

Open `src/ai_orgdesign/labs/m15.py` in your checkout. Find `inputs` inside `demo`. For each of its three records, predict the value returned by `route(record)`. Compare the list named `actual` with the three `expected` entries in `REQUIREMENTS`. The [programming reference](../../reference/python-patterns.md) explains these patterns with small examples, and the [technical foundations](../../reference/technical-foundations.md) introduces transactions, concurrency and neural calculations before their use.

## Write acceptance and rejection conditions

The three demonstrated outcomes are `review`, `deny` and `needs_evidence`; `matches` is true for those supplied examples. The function also returns `compare_policy` when quantities agree, so the demonstration does not exercise every possible output. In this small requirements exercise, `review` means a discrepancy needs human investigation. It is not the narrower damaged-goods label used by the extended four-route task. Agreement between quantities produces `compare_policy` rather than automatic closure. This deliberately avoids using numerical agreement as sufficient evidence that the customer problem is resolved.

Acceptance conditions should be observable. “The system handles errors” is too vague. Specify which input is refused, whether the attempt changes state, what the caller sees and who receives unresolved work. A failed test is useful information about the contract; suppressing an exception merely to obtain a successful notebook run destroys that information.

## Compare another arrangement

An intake form, a record-comparison script or a better source feed may solve the first problem without generation. A coding agent can help implement the agreed slice, but its proposed code must face the same acceptance cases and review as manually written code.

Compare the alternatives on the same task boundary. Include work transferred to another person or service, information that becomes unavailable and new maintenance obligations. A component-level speed gain can be real while the complete service remains slower or harder to investigate.

## Exercise and worked answer

Add an acceptance example with equal quantities but a damaged box. Identify which missing input and policy rule are needed before the pilot can handle that case.

**Worked answer.** Quantity comparison cannot recognise condition or contractual remedy. The pilot needs an explicit damage report, supporting evidence and an agreed review route. Expanding the schema and examples changes scope; changing a prompt alone would hide that change. Keep damaged-goods cases outside automated handling until the revised specification is tested.

Carry that answer into the design record: required input, permitted contribution, acceptance owner, escalation trigger, recovery route and evidence for any benefit claim. The design record describes who will do the work and what rules they will follow. Observing actual cases shows whether those roles and rules work as planned.

## Practical activity: Inspect generated code before allowing a restricted execution.


### Predict and follow the values

Does this restricted exercise permit arbitrary generated Python?

```python
from ai_orgdesign.code_generation import compile_routing
try:
    compile_routing("def route_case(case):\n    return open('private.txt')")
except ValueError:
    print("File access is outside the exercise subset")
else:
    raise AssertionError("Disallowed code accepted")
```

The quoted function is input to the course's restricted routing compiler. It contains a request to open a file, outside the permitted routing operations. A rejection enters the expected exception branch. If it were accepted, the exercise raises a failure. This checks one restriction in this particular teaching language.

### Complete the exercise

**Worked answer.** No. Calls, imports, attributes, loops and mutation are refused. This is not a general-purpose sandbox.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Interpret this exercise’s route

The local requirements exercise uses `review` for discrepancy investigation and also has a `compare_policy` outcome for matching quantities. The extended four-route brief uses `investigate` for a discrepancy and a narrower `review` label for qualitative concerns. The [routing crosswalk](../../reference/case-data-guide.md#routing-vocabulary-belongs-to-a-task) keeps these contracts distinct.

## Apply it to a new case

Write an acceptance and a refusal condition for preparing a brief when packaging units differ.

Record your answer before checking the solution.

### Worked solution for the new case

Accept only comparable item and unit records with identifiable sources. Preserve both accounts and ask for clarification when units differ. Keep the case assigned to an investigator.

## What to remember

A quantity rule cannot resolve a damage report on its own. The contract specifies the evidence, the response and what the next person must do.

## What this means for the business process

Put missing evidence and damaged deliveries into the acceptance examples, and send them to an investigator with a clear reason. Have that receiving role check the criteria before treating the contract as ready.

For the research behind this design choice, read [Four questions for a usable contribution](../../reference/research/02-coordination.md#four-questions-for-a-usable-contribution).

## Next lesson

The next workshop inspects model-proposed code and uses those acceptance cases to decide whether it behaves as required. [Lesson 15.5: Trace scope, evidence and discrepancy rules](05-source-walkthrough.md).
