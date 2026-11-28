# Lesson 16.2: Measure a bounded run without inventing usage

[Download the matching notebook](/downloads/16-02-code-workshop.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Read duration and provider-reported usage separately, and state the assumptions in a cost estimate. This lets Harbour assess spending without inventing missing measurements.

## Business context: Harbour

A stopwatch can measure elapsed time. It cannot tell how many tokens the provider counted. In the live lab, read usage from the provider's returned information and preserve any missing value as unknown. Then distinguish what was measured from any cost estimated by applying a price.

Inspect actual response status, model identity, usage and elapsed time.

[Company and supply-chain context](../../HARBOUR.md) · [Module 16 business situation](../../reference/harbour-learning-journey.md#module-16)

Find the input and output counts in the provider record. Keep them separate from elapsed time and estimated cost. If a usage value is missing, preserve that fact.

## Practical activity: Measure actual provider usage for a live contribution.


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

Are token counts supplied by the provider the same as a complete service cost?

```python
print("The live cell records the returned model, response ID, status, tokens and duration.")
```

The offline line describes the information a future request could record. Once the live request returns, separate `answer.text` from the run record. The text is what an adviser might read. The model identifier, status, token counts and duration help an engineer investigate what happened. If the call was skipped there is no measured duration or usage for it.

### Use the live model

After [API setup](../../reference/live-model-guide.md), live mode sends an actual request with the exercise’s fictional data. With live mode off, this block reports that it skipped the request. When a result is returned, read its status and any facts separately from the wording.

```python
if RUN_LIVE:
    answer=gateway.generate("Explain the order-versus-receipt distinction in one sentence.")
    print(answer.text)
    print(answer.record)
    print(gateway.ledger())
else:
    print("Live exercise not run. Set COURSE_LIVE_MODE=1 in the local .env when ready.")
```

A failed or incomplete result must remain visible. The [live-model guide](../../reference/live-model-guide.md) explains authentication, quota, timeout, refusal and response-format problems, with the offline verification route kept separate.

### Complete the exercise

**Worked answer.** No. They support an inference-usage calculation, while review, storage and other operating work remain separate.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Estimate the price of 1,000 input and 200 output tokens at 1 and 4 units per million respectively. Give a sentence to explain the scope.

Record your answer before checking the solution.

### Worked solution for the new case

The estimate is 0.0018 units under those rates. It covers the assumed model usage and leaves review, storage and failed-case handling to be counted separately.

```python
from ai_orgdesign.labs.m16 import estimate_cost

assert abs(estimate_cost(1000, 200, 1, 4) - 0.0018) < 1e-12
```

## What to remember

Time can be measured locally. Usage comes from the provider when available. An estimate depends on stated prices and describes only the included resources.

## What this means for the business process

Set a spend limit for the model contribution and keep missing usage visible. Include review, storage and correction work in the service comparison so a lower inference cost does not hide effort elsewhere.

For the research behind this design choice, read [Whose benefit, and at which point in time?](../../reference/research/04-implementation.md#whose-benefit-and-at-which-point-in-time).

## Next lesson

The next lesson asks who receives this evidence and how to direct feedback to the cause of a problem. [Lesson 16.3: Design the work, responsibility and learning](03-business-and-organisation.md).
