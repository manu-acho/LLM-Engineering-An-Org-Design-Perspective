# Lesson 20.5: Trace comparable evidence and release conditions

[Download the matching notebook](/downloads/20-05-source-walkthrough.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Check what makes release evidence comparable and trace how the service restores an earlier version. Harbour needs a recovery decision that also accounts for cases already affected.

## Business context: Harbour

If a release turns out to be worse, rollback restores a previously selected version. It should not rewrite what that version was or erase the record of the release. Follow what was measured before promotion and what remains available to restore the service.

Trace proposal, promotion and rollback without treating a candidate as already in use.

[Company and supply-chain context](../../HARBOUR.md) · [Module 20 business situation](../../reference/harbour-learning-journey.md#module-20)

Follow the active version before and after rollback. Check that the prior configuration becomes active while the history remains available to investigate affected cases.

## Practical activity: Keep a rollback target without rewriting immutable versions.


### Predict and follow the values

Does rollback unsend a customer message already delivered?

```python
from tempfile import TemporaryDirectory
from pathlib import Path
from ai_orgdesign.governance import Versions
with TemporaryDirectory() as directory:
    registry=Versions(Path(directory)/"versions.json");registry.propose("candidate","New wording")
    report={"n":2,"dataset_hash":"same","accuracy":1.,"unsafe":0,"cost":10,"cost_unit":"tokens"}
    registry.promote("candidate",report,report,human_approved=True)
    assert registry.read()["current"]=="candidate"
    print("Rollback target selected:",registry.rollback(human_approved=True))
```

Track the registry's current version before a candidate is selected and after rollback. Compare this saved state with the evaluation report supplied to the decision. The report describes the reasons for change, while the registry determines which version will be selected next. Restoring the selection still leaves earlier customer work to review.

### Complete the exercise

**Worked answer.** No. It changes the selected configuration; external consequences require reconciliation.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

After restoring the previous configuration, identify an action that recovery must still handle.

Record your answer before checking the solution.

### Worked solution for the new case

Check whether customers received an unsupported update during the faulty release. Assign the case owner to verify and correct those messages as needed.

## What to remember

Rollback changes the selected version and keeps the release history. It cannot reverse business effects that already occurred.

## What this means for the business process

Pair rollback with a plan to identify and reconcile affected cases. Give the release owner and case owners distinct tasks so restoring the configuration leads to follow-up where needed.

For the research behind this design choice, read [Documentation and auditing support accountability but do not replace it](../../reference/research/08-governance-and-accountability.md#documentation-and-auditing-support-accountability-but-do-not-replace-it).

## Next lesson

The final lesson combines drafting, review, retries and evaluation and asks what those results establish about the whole service. [Lesson 20.6: Complete a defensible service decision](06-design-lab.md).
