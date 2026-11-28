# Lesson 5.5: Follow filtering, vectorisation and ranking

[Download the matching notebook](/downloads/05-05-source-walkthrough.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Follow the route from allowed documents to a generated brief, then check the source and quantity fields. This gives Harbour a way to see where a claim changed.

## Business context: Harbour

A draft that sounds right may still turn a reported quantity into a verified fact. Follow the exercise from the set of documents it may search, to the pieces it finds, to the brief it returns. Check the actual fields for quantities and source labels, even if the prose sounds natural. Matching the expected fields in this example is one check on the draft.

Trace the selected evidence into the actual generated brief and inspect unsupported additions.

[Company and supply-chain context](../../HARBOUR.md) · [Module 5 business situation](../../reference/harbour-learning-journey.md#module-5)

First see which source documents the query finds. In the live result, compare the reported amount and source identifiers with the inputs. This separates retrieval from the checks applied to the draft.

## Practical activity: Retrieve evidence, generate a brief and check its structured facts.


The notebook is the easiest way to run this activity. The code cell beginning `from ai_orgdesign.workspace import project_root, live_mode` loads the course settings. `ROOT` records where the course files are, and `RUN_LIVE` records whether the optional provider call is enabled. The local steps can be read with live mode off. When running the snippets outside the notebook, use this setup once from a prepared checkout:

```python
from ai_orgdesign.workspace import project_root, live_mode
ROOT = project_root()
RUN_LIVE = live_mode()
if RUN_LIVE:
    from ai_orgdesign.provider import Gateway
    gateway = Gateway(max_requests=12, max_output_tokens=1000)
print("Live mode:", RUN_LIVE)
```

### Predict and follow the values

What customer-reported quantity must the generated brief preserve?

```python
from ai_orgdesign.case_data import get_case
from ai_orgdesign.investigation import policy_hits
case = get_case()
hits = policy_hits(case)
print({"case":case,"retrieved_policy_ids":[hit["id"] for hit in hits]})
```

First `get_case()` supplies the case and its source identifiers. Then `policy_hits(case)` uses the case to look for relevant policy. The expression inside brackets picks just the ID from each returned hit. Trace one policy ID back to its text before making a claim. A list of IDs on screen shows what was retrieved and still leaves the adviser to judge applicability.

### Use the live model

After [API setup](../../reference/live-model-guide.md), live mode sends an actual request with the exercise’s fictional data. With live mode off, this block reports that it skipped the request. When a result is returned, read its status and any facts separately from the wording.

```python
if RUN_LIVE:
    from ai_orgdesign.investigation import draft
    result = draft(gateway)
    print(result["brief"])
    print(result["record"])
    assert result["brief"]["reported"] == 10
else:
    print("Live exercise not run. Set COURSE_LIVE_MODE=1 in the local .env when ready.")
```

A failed or incomplete result must remain visible. The [live-model guide](../../reference/live-model-guide.md) explains authentication, quota, timeout, refusal and response-format problems, with the offline verification route kept separate.

### Complete the exercise

**Worked answer.** Ten. Supplying context is only the start; the returned facts and sources still need checking.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Propose a returned brief that contains the right quantity but cites an invented source. State which validation should refuse it and what work remains.

Record your answer before checking the solution.

### Worked solution for the new case

A source check should reject identifiers outside the supplied evidence. An adviser or source owner must still establish the right evidence rather than silently replacing the unsupported identifier.

## What to remember

Finding and supplying evidence are different from checking the resulting draft. A field can hold the right number but assign it the wrong status.

## What this means for the business process

Before displaying a generated brief as usable, check that each key claim points to a permitted source and preserves whether it was recorded or reported. Route unsupported fields back for investigation instead of making the adviser reverse-engineer the draft.

For the research behind this design choice, read [Worked design: a quantity agreement](../../reference/research/07-infrastructure-and-standards.md#worked-design-a-quantity-agreement).

## Next lesson

Next design the source registry and correction process that keep those checks reliable as records and policies change. [Lesson 5.6: Build an organisational knowledge service](06-design-lab.md).
