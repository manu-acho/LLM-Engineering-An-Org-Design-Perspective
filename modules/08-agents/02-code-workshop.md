# Lesson 8.2: Record a simulated decision and safe retry

[Download the matching notebook](/downloads/08-02-code-workshop.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Trace a decision and its retry through a local database. Harbour needs to know whether an interrupted request already changed a case before asking someone to try again.

## Business context: Harbour

If an adviser clicks twice after a slow response, Harbour should not record two decisions. A retry is a repeated attempt after an uncertain result. In the local simulation, follow the identifier that tells the program it has already handled that command, and distinguish it from the version number used to tell whether the case has changed.

Inspect the case state and evidence needed before a contribution can enter review.

[Company and supply-chain context](../../HARBOUR.md) · [Module 8 business situation](../../reference/harbour-learning-journey.md#module-8)

Find the initial case version and the key for the decision request. A retry sends the same key and same request details. Compare the first and second results to see whether the case advanced twice.

## Practical activity: Commit a versioned simulated decision exactly once in the local database.


A `with` block manages a resource lifetime. The indented operations run while the resource is open; cleanup follows when the block exits.

### Predict and follow the values

Which version should the committed result contain?

```python
from tempfile import TemporaryDirectory
from pathlib import Path
from ai_orgdesign.business import CaseStore
with TemporaryDirectory() as directory:
    store = CaseStore(Path(directory)/"case.db")
    store.seed()
    first = store.decide("H-17","north","reviewer","manager",1,"return","one-command")
    retry = store.decide("H-17","north","reviewer","manager",1,"return","one-command")
    assert first == retry
    print(first)
```

Follow the command key across the two calls to `decide`. Both calls represent the same attempt to return the case. The database stores the first decision so the caller can recover its receipt on retry. Compare the receipts before interpreting the case version. Changing the key would tell the service this is a separate command.

### Complete the exercise

**Worked answer.** Version two. The identical retry retrieves the first result rather than adding another decision.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Use the same action identity twice, then consider a second action with another identity and an old case version. Predict how each should be handled.

Record your answer before checking the solution.

### Worked solution for the new case

The repeat can return the existing result. The new stale command should be refused and referred for a fresh review. A different identity alone is insufficient.

## What to remember

A repeat of the same command can return its stored result. The case version records which state was reviewed. The exercise checks one local decision.

## What this means for the business process

Give each decision request a stable identity and show the stored outcome to the adviser on retry. For a credit handled in another system, agree how Finance checks that system before retrying an uncertain action.

For the research behind this design choice, read [Documentation and auditing support accountability but do not replace it](../../reference/research/08-governance-and-accountability.md#documentation-and-auditing-support-accountability-but-do-not-replace-it).

## Next lesson

Next put that recording mechanism beside the people, dependencies and acceptance rules needed to operate the workflow. [Lesson 8.3: Designing an operating organisation around the workflow](03-business-and-organisation.md).
