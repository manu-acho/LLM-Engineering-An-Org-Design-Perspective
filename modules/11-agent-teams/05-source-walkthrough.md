# Lesson 11.5: Find missing prerequisites and task cycles

[Download the matching notebook](/downloads/11-05-source-walkthrough.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Detect missing prerequisites and task cycles, and inspect actual overlap between independent calls. This helps Harbour separate scheduling errors from necessary waits.

## Business context: Harbour

A cycle occurs if task A waits for B and B waits for A. Neither can begin. First check that all named prerequisites exist and can be completed in some order. Then compare independent calls in a live run and see whether their work overlaps in time. Being allowed to overlap and actually overlapping are different claims.

Compare observed parallel execution time with the human work still waiting afterwards.

[Company and supply-chain context](../../HARBOUR.md) · [Module 11 business situation](../../reference/harbour-learning-journey.md#module-11)

Use the dependency example to see which tasks can start. Then distinguish permission to overlap from elapsed work observed in the live run. The coordinator still waits for both required results.

## Practical activity: Run genuinely overlapping specialist calls and inspect elapsed work.

 An asynchronous operation can suspend while compatible work proceeds. The notebook uses await to obtain its result; this is different from a business acceptance acknowledgement.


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

Can the coordinator run before both required specialists finish?

```python
import time
print("The live cell runs the two independent specialists concurrently, then coordinates their outputs.")
```

The first print describes the plan. The live call is where two independent requests can be in progress together. Follow their separate results into the coordinating step. If one returns quickly and the other never returns, explain why a short duration for the first specialist alone tells you little about the time to a usable brief.

### Use the live model

After [API setup](../../reference/live-model-guide.md), live mode sends an actual request with the exercise’s fictional data. With live mode off, this block reports that it skipped the request. When a result is returned, read its status and any facts separately from the wording.

```python
if RUN_LIVE:
    from ai_orgdesign.investigation import team
    started=time.perf_counter()
    result = await team(gateway,parallel=True)
    print(result)
    print("Observed elapsed seconds:",time.perf_counter()-started)
else:
    print("Live exercise not run. Set COURSE_LIVE_MODE=1 in the local .env when ready.")
```

A failed or incomplete result must remain visible. The [live-model guide](../../reference/live-model-guide.md) explains authentication, quota, timeout, refusal and response-format problems, with the offline verification route kept separate.

### Complete the exercise

**Worked answer.** No. Parallel preparation does not remove the dependency on both results.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Sketch a two-task cycle, break it and identify what might run in parallel afterwards.

Record your answer before checking the solution.

### Worked solution for the new case

If dispatch waits for policy and policy waits for dispatch, neither starts. Remove the unnecessary dependency so both independent reads can run, then wait for both in the comparison.

```python
from ai_orgdesign.labs.m11 import order_tasks

try:
    order_tasks({"dispatch": ["policy"], "policy": ["dispatch"]})
except ValueError as error:
    assert "Cyclic" in str(error)
else:
    raise AssertionError("The cycle must be refused")
order = order_tasks({"dispatch": [], "policy": [], "compare": ["dispatch", "policy"]})
assert order[-1] == "compare"
```

## What to remember

A cycle prevents the affected tasks from starting. Independent calls can overlap, while the combined result still waits for its required inputs.

## What this means for the business process

Check configurations before assigning work, then compare elapsed time with the time spent integrating results. Parallel work can shorten independent reads while leaving the receiving bottleneck intact.

For the research behind this design choice, read [Identify what depends on what](../../reference/research/02-coordination.md#identify-what-depends-on-what).

## Next lesson

Next compare the work saved by specialist roles with the added cost of getting their results to fit together. [Lesson 11.6: Divide work where specialisation earns its integration cost](06-design-lab.md).
