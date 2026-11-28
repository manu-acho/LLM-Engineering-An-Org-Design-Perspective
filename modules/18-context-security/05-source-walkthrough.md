# Lesson 18.5: Test scope denial and policy freshness

[Download the matching notebook](/downloads/18-05-source-walkthrough.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Distinguish a refused read from a decision rejected because policy has changed. This helps Harbour route each refusal to the right person.

## Business context: Harbour

A case can be accessible while the policy used to draft a decision has since changed. Follow one denied lookup and one decision refused for using an older policy. Both checks can prevent action, but they answer different questions and may need different remedies.

Trace policy selection, validation and failure handling through the actual implementation.

[Company and supply-chain context](../../HARBOUR.md) · [Module 18 business situation](../../reference/harbour-learning-journey.md#module-18)

Read the case version and policy version separately. Hold the case version fixed while sending an old policy version to see which check refuses the decision.

## Practical activity: Reject a decision made against an obsolete policy version.


### Predict and follow the values

Which policy version does the seeded case require?

```python
from tempfile import TemporaryDirectory
from pathlib import Path
from ai_orgdesign.business import CaseStore
with TemporaryDirectory() as directory:
    store=CaseStore(Path(directory)/"case.db");store.seed()
    try:
        store.decide("H-17","north","reviewer","manager",1,"return","stale",policy_version=1)
    except ValueError:
        print("Stale policy rejected before commit")
    else:
        raise AssertionError("Stale policy accepted")
```

The decision request names a case version and a policy version. Trace the old policy version into the error branch and inspect the case afterwards. Refusal should leave its state unchanged. An engineer diagnosing this response should establish which policy the reviewer saw before allowing a fresh decision.

### Complete the exercise

**Worked answer.** Two. The version check detects a mismatch; an organisational policy owner must still decide transition rules.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

### Programming practice

Write current(submitted, required) to reject a stale policy version.

Start with the placeholder in the notebook, then compare with this worked solution. The contrasting checks are part of understanding the contract.

```python
def current(submitted, required):
    return submitted == required

assert current(2,2) is True
assert current(1,2) is False
```


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Test a decision that has a current case revision but an old policy version. State the expected outcome and who resolves the transition.

Record your answer before checking the solution.

### Worked solution for the new case

The service refuses the outdated basis. The policy owner decides transition rules, and the authorised reviewer acts under current rules.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from ai_orgdesign.business import CaseStore

with TemporaryDirectory() as folder:
    store = CaseStore(Path(folder) / "old-policy.db")
    store.seed()
    before = store.read("H-17", "north")
    try:
        store.decide(
            "H-17", "north", "reviewer", "manager", before["version"],
            "return", "policy-test", policy_version=before["policy_version"] - 1,
        )
    except ValueError as error:
        assert "Policy changed" in str(error)
    else:
        raise AssertionError("An old policy must be refused")
    assert store.read("H-17", "north") == before
```

## What to remember

A scope check decides whether the caller may see the case. A version check detects a changed policy. Neither by itself decides how to treat cases caught in transition.

## What this means for the business process

Let the access owner handle legitimate access problems and the policy owner set transition rules. Require a fresh review when the previous policy no longer supports the decision.

For the research behind this design choice, read [Decision premises](../../reference/research/03-decisions.md#decision-premises).

## Next lesson

The next lesson uses these different failures to write a security and ownership decision for the service. [Lesson 18.6: Complete a defensible service decision](06-design-lab.md).
