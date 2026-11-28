# Lesson 2.2: Follow a conversation through a validated tool

[Download the matching notebook](/downloads/02-02-code-workshop.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Trace a case lookup from its requested operation and arguments to the returned record. The exercise shows how Harbour can offer a useful lookup within a regional access boundary.

## Business context: Harbour

Think of a tool as a named operation the application can perform, such as looking up case H-17. The request names the operation and its input, the case identifier. The application also checks which region the caller may access. In the first code block that reads the case, follow those three inputs to the returned record. Ten is the quantity the customer reported. A successful lookup confirms what the record contains, not how many boxes arrived.

A lookup should expose only the case allowed by the application’s trusted regional scope.

[Company and supply-chain context](../../HARBOUR.md) · [Module 2 business situation](../../reference/harbour-learning-journey.md#module-2)

The first lookup names the tool, supplies a dictionary containing the case identifier, and supplies a region. The value returned under reported is the one to compare with the customer account. The live loop is a separate run in which the model can request the lookup.

## Practical activity: Trace an allowed lookup through validation before using a model.

A tool is a named application capability. A model can request a tool, but application code checks its name, arguments and scope before execution.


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

A tenant names the caller's authorised organisational scope. This exercise uses north and south as regions. It is an application parameter supplied from trusted identity, not a role a model can grant itself.

### Predict and follow the values

What reported quantity should the allowed lookup return?

```python
from ai_orgdesign.agent_loop import execute
record = execute("lookup_case", {"case_id":"H-17"}, "north")
print(record)
assert record["reported"] == 10
```

Follow the three arguments to `execute` in order. The first selects a tool, the second supplies H-17, and the third limits the lookup to north. The returned record is stored in `record`. Square brackets open the field named `reported`. The assertion checks that it holds 10. Try the same read within the south scope and explain where the lookup must stop before a draft can be prepared.

### Use the live model

After [API setup](../../reference/live-model-guide.md), live mode sends an actual request with the exercise’s fictional data. With live mode off, this block reports that it skipped the request. When a result is returned, read its status and any facts separately from the wording.

```python
if RUN_LIVE:
    from ai_orgdesign.agent_loop import investigate
    result = investigate(gateway, "Read H-17 and explain what the record establishes.")
    print(result)
else:
    print("Live exercise not run. Set COURSE_LIVE_MODE=1 in the local .env when ready.")
```

A failed or incomplete result must remain visible. The [live-model guide](../../reference/live-model-guide.md) explains authentication, quota, timeout, refusal and response-format problems, with the offline verification route kept separate.

### Complete the exercise

**Worked answer.** Ten is the customer report, while actual receipt remains unknown.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Repeat the same case lookup using a caller scope that lacks access. Predict the result before running it and explain what the adviser should see.

Record your answer before checking the solution.

### Worked solution for the new case

The application refuses the read before returning the case. Show that the case is unavailable to this caller and give a route for requesting access without exposing details.

```python
from ai_orgdesign.agent_loop import execute

try:
    execute("lookup_case", {"case_id": "H-17"}, "south")
except PermissionError:
    print("Case unavailable in this scope.")
else:
    raise AssertionError("The request must be refused")
```

## What to remember

Application code checks the tool name, input and permitted scope. The returned quantity of ten is a customer report.

## What this means for the business process

Derive the allowed region from the caller's verified identity, and keep the source status on the returned number. These checks answer two different questions: who can see the record and what the record supports.

For the research behind this design choice, read [Permission and authority](../../reference/research/03-decisions.md#permission-and-authority).

## Next lesson

With an allowed read in hand, the next lesson asks who can suggest, approve and carry out a remedy. [Lesson 2.3: Who decides when the assistant can act?](03-business-and-organisation.md).
