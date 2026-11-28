# Lesson 19.5: Start and inspect the local case service

[Download the matching notebook](/downloads/19-05-source-walkthrough.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Trace the difference between preparing a draft, reading it and recording a review decision. Learn to identify which response shows saved information and which one records a decision.

## Business context: Harbour

The live notebook uses a test client to prepare a draft and read it back inside Python. The terminal rehearsal below checks the service over a local network connection. The capstone adds the separate review command and verifies recovery after a restart.

Follow an actual generated draft through local HTTP persistence and later retrieval.

[Company and supply-chain context](../../HARBOUR.md) · [Module 19 business situation](../../reference/harbour-learning-journey.md#module-19)

Keep three responses distinct. Draft preparation returns the contribution, retrieval reads what is saved, and a manager decision records a separate state change. The terminal rehearsal tests a running process over a local network connection.

## Practical activity: Prepare and read an authenticated draft over the local HTTP interface.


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

Does the static reading website run the Python application?

```python
print("Start the local server separately with: uv run --locked python -m ai_orgdesign.serve")
print("Its default endpoint is http://127.0.0.1:4192; Ctrl+C stops its Terminal process.")
```

The printed launch command starts a server only when someone actually runs it in a terminal. The notebook's test client instead sends requests inside the Python process. Both can exercise a handler. Only the terminal rehearsal lets you try connecting to a listening local address and see what happens when the process stops.

### Use the live model

After [API setup](../../reference/live-model-guide.md), live mode sends an actual request with the exercise’s fictional data. With live mode off, this block reports that it skipped the request. When a result is returned, read its status and any facts separately from the wording.

```python
if RUN_LIVE:
    from tempfile import TemporaryDirectory
    from pathlib import Path
    from fastapi.testclient import TestClient
    from ai_orgdesign.labs.m19 import create_app
    token="fictional-live-http-token"
    with TemporaryDirectory() as directory:
        app=create_app(Path(directory)/"service.db",{token:{"id":"reviewer","role":"manager","tenant":"north"}},gateway=gateway)
        with TestClient(app) as client:
            headers={"x-course-token":token}
            prepared=client.post("/cases/H-17/drafts",headers=headers)
            prepared.raise_for_status()
            saved=client.get("/cases/H-17/drafts",headers=headers)
            saved.raise_for_status()
            print(saved.json())
else:
    print("Live exercise not run. Set COURSE_LIVE_MODE=1 in the local .env when ready.")
```

A failed or incomplete result must remain visible. The [live-model guide](../../reference/live-model-guide.md) explains authentication, quota, timeout, refusal and response-format problems, with the offline verification route kept separate.

### Complete the exercise

**Worked answer.** No. The course reader and the Python service are separate processes.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Run the case journey or read the worked requests, then design one failure to inject between draft and review.

Record your answer before checking the solution.

### Worked solution for the new case

Change the case version after drafting or attempt the review with a stale version. The previous draft can be read but the stale command must not be applied.

## Rehearse the network path locally

The notebook's test client calls the application inside Python. To rehearse a separate process listening for requests, open a terminal at the course root. Put a long random teaching token in the local `.env` as `COURSE_SERVICE_TOKEN`. Keep the value out of the notebook and any submission. Run the following command. The setting before `uv` keeps model calls off for this rehearsal.

```sh
COURSE_OFFLINE_TEST=1 uv run --locked python -m ai_orgdesign.serve
```

Open `http://127.0.0.1:4192/docs` on the same machine. From that page, try `GET /health`, then `GET /cases/{case_id}` with case `H-17`. Try the case read first with the token field empty and again with your teaching token in the `x-course-token` field. Record the status codes, then stop the process with Ctrl+C. A health response should be 200, a read without a token should be 401 and an authenticated read should be 200. The case version depends on what is already saved in `outputs/harbour.db`. Use the isolated notebook exercise for any writes or retry experiments.

An authorised local read verifies the network path and local access check. The service uses a teaching identity and local storage. A customer rollout would need the agreed identity system, protected network access, tested recovery and a service owner.

## What to remember

The requests have distinct purposes and checks. A successful read reports what was stored. A review has its own conditions and changes a different part of the case.

## What this means for the business process

Use the full request journey as a release check and keep the adviser-facing status aligned with recorded case events. A working browser page on its own cannot establish what the case service has done.

For the research behind this design choice, read [Activities, events, roles and objects](../../reference/research/09-process-architecture.md#activities-events-roles-and-objects).

## Next lesson

Next use that evidence to define an incident handover and judge what else Harbour needs before relying on the service. [Lesson 19.6: Complete a defensible service decision](06-design-lab.md).
