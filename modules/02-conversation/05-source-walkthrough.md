# Lesson 2.5: Trace call identity, scope and incremental output

[Download the matching notebook](/downloads/02-05-source-walkthrough.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Follow a tool call identifier, its allowed inputs and the pieces of its response. This helps Harbour avoid attaching a reply to the wrong request or confusing a match with permission.

## Business context: Harbour

Suppose two requests ask for the same case at the same time. The case number identifies the subject of both requests; a call identifier tells the application which request a result belongs to. Inspect that identifier separately from the region and the partial text. A correct identifier does not make a cross-region lookup permissible.

Inspect whether the returned object is an answer or a request to fetch evidence before treating the lookup as performed.

[Company and supply-chain context](../../HARBOUR.md) · [Module 2 business situation](../../reference/harbour-learning-journey.md#module-2)

The local cell reads the allowed argument names. In the live cell, inspect the status and whether the response actually contains a tool call before reading its identifier. An inspection of a model proposal is a different step from carrying out the lookup.

## Practical activity: Inspect the actual response object before hiding it behind a helper.

The SDK returns an object with named attributes such as status and output. A function_call is an output item requesting an operation; it is not a receipt proving the operation ran.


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

May the lookup accept an extra role field under this schema?

```python
from ai_orgdesign.agent_loop import TOOLS
print(TOOLS[0]["name"])
print(TOOLS[0]["parameters"])
assert TOOLS[0]["parameters"]["additionalProperties"] is False
```

In `TOOLS[0]["parameters"]`, zero selects the first tool description and the word in brackets opens its input rules. Find the rule for extra fields. A value of `False` tells a caller which request shape is allowed. Follow the lookup in Lesson 2.2 to see where application code also checks access when a request arrives.

### Use the live model

After [API setup](../../reference/live-model-guide.md), live mode sends an actual request with the exercise’s fictional data. With live mode off, this block reports that it skipped the request. When a result is returned, read its status and any facts separately from the wording.

```python
if RUN_LIVE:
    raw, record = gateway.request([{"role":"user","content":"Read case H-17 using the tool."}], instructions="Use lookup_case; do not invent the case facts.", tools=TOOLS)
    print("Status:", raw.status)
    print("Output item types:", [item.type for item in raw.output])
    print(record)
else:
    print("Live exercise not run. Set COURSE_LIVE_MODE=1 in the local .env when ready.")
```

A failed or incomplete result must remain visible. The [live-model guide](../../reference/live-model-guide.md) explains authentication, quota, timeout, refusal and response-format problems, with the offline verification route kept separate.

### Complete the exercise

**Worked answer.** No. The tool schema permits case_id only; the application still performs its own permission check.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Imagine two responses arrive out of order for the same case. Specify the two checks the application needs before displaying either result.

Record your answer before checking the solution.

### Worked solution for the new case

Match the call identifier to the right outstanding request and verify the caller may read the case. A correct match does not convey permission. Track completion separately from the fragments displayed.

## What to remember

A call identifier matches a result to its request. The tool schema describes inputs, and application checks still establish access. A fragment can arrive before a final response.

## What this means for the business process

Retain both the case and call identifiers on lookup results, and check scope separately. The receiving step needs enough information to attach the result to the right work and to distinguish an incomplete run from an accepted result.

For the research behind this design choice, read [Four questions for a usable contribution](../../reference/research/02-coordination.md#four-questions-for-a-usable-contribution).

## Next lesson

The next lesson turns these checks into a design choice about how much freedom the assistant and advisers should have. [Lesson 2.6: Allocate discretion across a conversational service](06-design-lab.md).
