# Lesson 19.2: Exercise authenticated HTTP routes

[Download the matching notebook](/downloads/19-02-code-workshop.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Follow an authenticated local request to the permitted route. Use the returned status to distinguish an identity failure from the result of reading a case.

## Business context: Harbour

HTTP is a set of rules for exchanging requests and responses. A route combines the kind of request with a path, such as a request to read a case. In the local lab, find the authentication check that happens before the case is returned. Compare the response for a valid caller with what the service sends when it cannot establish identity.

Inspect authentication, scoped reads and versioned simulated decisions.

[Company and supply-chain context](../../HARBOUR.md) · [Module 19 business situation](../../reference/harbour-learning-journey.md#module-19)

Read the request path and the status code together. A 401 means that this request did not establish identity. The allowed read returns a record only after the service checks the caller.

## Practical activity: Authenticate a local request before reading case state.


### Predict and follow the values

Which status does the unauthenticated read receive?

```python
from tempfile import TemporaryDirectory
from pathlib import Path
from fastapi.testclient import TestClient
from ai_orgdesign.labs.m19 import create_app
token="fictional-notebook-token"
with TemporaryDirectory() as directory:
    app=create_app(Path(directory)/"api.db",{token:{"id":"reviewer","role":"manager","tenant":"north"}})
    with TestClient(app) as client:
        assert client.get("/cases/H-17").status_code==401
        response=client.get("/cases/H-17",headers={"x-course-token":token})
        response.raise_for_status()
        print(response.json())
```

Follow the token through the example. The application is created with a mapping from a fictional token to an identity, role and region. The test client can first omit that token and then include it in a header. Compare the statuses on the same case path. This isolates authentication from changes to the case or the request target.

### Complete the exercise

**Worked answer.** 401. The token in this cell is an explicit fictional fixture, not a credential for a real service.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Send or trace two local reads, with and without a valid teaching credential. Compare the responses without printing the credential.

Record your answer before checking the solution.

### Worked solution for the new case

An allowed read succeeds. The unauthenticated one returns 401 and does not disclose case evidence.

```python
from ai_orgdesign.labs.m19 import demo

local_result = demo()
assert local_result["unauthenticated"] == 401
assert local_result["authorised"] == 200
```

## What to remember

An HTTP route combines a request method and path. The service checks the request before returning protected case state.

## What this means for the business process

Make rejected authentication actionable for support without disclosing case data. Define how advisers regain legitimate access and continue urgent work if that route is unavailable.

For the research behind this design choice, read [Select controls for the work that can actually be assessed](../../reference/research/08-governance-and-accountability.md#select-controls-for-the-work-that-can-actually-be-assessed).

## Next lesson

Next decide who handles faults after release and how they distinguish a running process from a service ready to handle cases. [Lesson 19.3: Design the work, responsibility and learning](03-business-and-organisation.md).
