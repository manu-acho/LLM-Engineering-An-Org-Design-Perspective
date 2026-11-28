# Lesson 16.5: Trace instruction identity, time and assumed cost

[Download the matching notebook](/downloads/16-05-source-walkthrough.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Trace an incomplete response, its instruction identity, duration and any usage. This helps Harbour account for failed work without treating partial text as an accepted brief.

## Business context: Harbour

The model may stop before returning a complete brief. Follow the run's status as well as the words it produced. Identify which version of the instruction ran, which time was measured and which price would have to be assumed to estimate cost. Partial text is not an accepted brief.

Trace an instruction version and distinguish measured usage from assumed prices.

[Company and supply-chain context](../../HARBOUR.md) · [Module 16 business situation](../../reference/harbour-learning-journey.md#module-16)

Read the returned status before reading any words from the response. The fixture exercises an incomplete reply. Its available usage counts can still belong in the run record.

## Practical activity: Inspect an incomplete response without accepting it as an answer.


### Predict and follow the values

Should a response marked incomplete count as a completed answer?

```python
import httpx
from openai import OpenAI
from ai_orgdesign.provider import Gateway,ModelRunError
body={"id":"offline-response","object":"response","created_at":1,"model":"offline-test","status":"incomplete","output":[],"usage":{"input_tokens":5,"output_tokens":5,"total_tokens":10}}
transport=httpx.MockTransport(lambda request:httpx.Response(200,json=body))
client=OpenAI(api_key="offline-fixture",base_url="https://course.invalid/v1",http_client=httpx.Client(transport=transport))
fixture=Gateway(client=client,model="offline-test",max_requests=1)
try:
    fixture.generate("fixture")
except ModelRunError as error:
    print("Expected incomplete-response failure:",error)
print(fixture.ledger())
```

The test supplies its own response through a mock transport, a local substitute for the network. Although it has token usage and a response ID, its status says incomplete. Trace what the gateway does with that status. Recording that a request consumed resources and accepting text for an investigator are separate decisions.

### Complete the exercise

**Worked answer.** No. Its usage may still exist and should not be discarded. This cell uses an offline transport, not a paid service.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

A provider returns an incomplete draft after spending tokens. Record the outcome and propose a recovery rule.

Record your answer before checking the solution.

### Worked solution for the new case

Retain the incomplete status and available usage without accepting the draft. Offer a bounded retry or manual handoff and preserve the original evidence.

## What to remember

Completion and resource use are separate facts. A refused or incomplete reply may still have a usage record. Estimated cost depends on the selected prices.

## What this means for the business process

Record the incomplete outcome and its available usage, then show the case owner whether a retry or manual route is required. Preserve failure records when judging the service so repeated partial runs remain visible.

For the research behind this design choice, read [Documentation and auditing support accountability but do not replace it](../../reference/research/08-governance-and-accountability.md#documentation-and-auditing-support-accountability-but-do-not-replace-it).

## Next lesson

The next lesson uses run records and observations of the work to decide what Harbour should investigate or change. [Lesson 16.6: Complete a defensible service decision](06-design-lab.md).
