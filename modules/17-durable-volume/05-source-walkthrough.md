# Lesson 17.5: Inspect ownership, waiting and completion

[Download the matching notebook](/downloads/17-05-source-walkthrough.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Trace one job as a lease expires and another worker takes it. Identify the checks that prevent an older owner from completing the same job.

## Business context: Harbour

Follow a case first claimed by one worker and then reclaimed by another after the lease expires. Identify the evidence that lets the second worker finish and makes the first worker's later result unacceptable. The case number has not changed, but permission to complete that attempt has.

Trace queue recovery and retry identity rather than assuming an external action occurs exactly once.

[Company and supply-chain context](../../HARBOUR.md) · [Module 17 business situation](../../reference/harbour-learning-journey.md#module-17)

Follow the time at which the first claim expires, then the owner after a second claim. The test tries to finish using the earlier owner, whose claim is no longer valid.

## Practical activity: Reclaim a lease while refusing the former owner's completion.


### Predict and follow the values

May attempt-3 reclaim this completed job?

```python
from tempfile import TemporaryDirectory
from pathlib import Path
from ai_orgdesign.business import CaseStore
with TemporaryDirectory() as directory:
    store=CaseStore(Path(directory)/"jobs.db");store.enqueue("one")
    assert store.claim("one","attempt-1",0)
    assert not store.claim("one","attempt-2",5)
    assert store.claim("one","attempt-2",11)
    store.finish("one","attempt-2",12)
    assert not store.claim("one","attempt-3",30)
print("Completed jobs are not reclaimed")
```

Trace the same job across the timed claims. Only the first worker holds the claim at the start. A second worker must wait until the first claim expires. After a new worker takes over, accepting a late completion from the first would assign two workers the same authority. Inspect both the attempt ID and the time.

### Complete the exercise

**Worked answer.** No. Expiration allows recovery of running work, not repetition of completed work.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Predict what happens when the old worker returns after a new owner has reclaimed the job. State what the incident record should contain.

Record your answer before checking the solution.

### Worked solution for the new case

Refuse the stale completion and retain the current owner and claim times. Investigate whether the old worker made an external change before retrying.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from ai_orgdesign.business import CaseStore

with TemporaryDirectory() as folder:
    store = CaseStore(Path(folder) / "late-worker.db")
    store.enqueue("job")
    assert store.claim("job", "first", now=0)
    assert store.claim("job", "second", now=11)
    try:
        store.finish("job", "first", now=12)
    except ValueError as error:
        assert "Lease" in str(error)
    else:
        raise AssertionError("The previous owner must be refused")
    store.finish("job", "second", now=12)
```

## What to remember

The case identity can stay fixed while the right to finish changes. Reclaiming running work does not authorise repeating completed work.

## What this means for the business process

Check the current claim before accepting a worker's result. If the older worker may have acted in an external system, reconcile that action with the system of record before repeating it.

For the research behind this design choice, read [Documentation and auditing support accountability but do not replace it](../../reference/research/08-governance-and-accountability.md#documentation-and-auditing-support-accountability-but-do-not-replace-it).

## Next lesson

The next lesson combines these checks with the business question of whether Harbour can sustain the review workload. [Lesson 17.6: Complete a defensible service decision](06-design-lab.md).
