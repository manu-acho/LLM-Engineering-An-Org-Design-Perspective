# Lesson 14.5: Run the actual MCP client and server exchange

[Download the matching notebook](/downloads/14-05-source-walkthrough.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Follow tool discovery and a real client/server request. Verify what the model can request and what the service actually permits.

## Business context: Harbour

The client asks the server what tools it offers, then requests a particular operation. Follow what was discovered and what was actually called; they are separate events. A model selecting a discovered tool does not bypass the server's checks on the request.

Follow a model’s proposed tool use through the actual MCP connection and observations.

[Company and supply-chain context](../../HARBOUR.md) · [Module 14 business situation](../../reference/harbour-learning-journey.md#module-14)

In the live exchange, the local server advertises tools. The client requests a selected tool and passes its observation back to the model. Follow discovery and invocation as distinct operations.

## Practical activity: Let a model use tools discovered through a real MCP exchange.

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

Is the model connected directly to a general database console?

```python
print("The live cell starts the local stdio server, discovers tools and returns their observations to the model.")
```

The offline message describes the exchange. In the live branch follow the model's proposed call to the local tool server and its observation back to the model. The operation name, the returned record and the final wording are three different things. Which would you inspect if the final wording mentioned a fact absent from the record?

### Use the live model

After [API setup](../../reference/live-model-guide.md), live mode sends an actual request with the exercise’s fictional data. With live mode off, this block reports that it skipped the request. When a result is returned, read its status and any facts separately from the wording.

```python
if RUN_LIVE:
    from ai_orgdesign.labs.m14 import model_exchange
    result=await model_exchange(gateway)
    print(result["text"])
    print(result["trace"])
else:
    print("Live exercise not run. Set COURSE_LIVE_MODE=1 in the local .env when ready.")
```

A failed or incomplete result must remain visible. The [live-model guide](../../reference/live-model-guide.md) explains authentication, quota, timeout, refusal and response-format problems, with the offline verification route kept separate.

### Complete the exercise

**Worked answer.** No. It receives the advertised narrow read capabilities.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

The client can list tools but a permitted call fails. Specify what to inspect before changing the prompt.

Record your answer before checking the solution.

### Worked solution for the new case

Check the target tool, arguments, connected service, caller scope and returned failure. Repair connectivity, access or the operation if that is where the failure occurred.

## What to remember

Discovery advertises operations. A later request names one operation and supplies arguments. The exercise exposes narrow reads.

## What this means for the business process

Keep discovery and case access as distinct checks. Test a request outside the caller's scope and assign an owner for refusals that block legitimate work, so integration has a route for correction.

For the research behind this design choice, read [Permission and authority](../../reference/research/03-decisions.md#permission-and-authority).

## Next lesson

Next read a completed proposal that brings this evidence together with scope, ownership and the comparison Harbour should run. [Lesson 14.6: Read a completed AI integration proposal](06-design-lab.md).
