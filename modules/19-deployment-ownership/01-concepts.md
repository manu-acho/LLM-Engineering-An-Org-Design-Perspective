# Lesson 19.1: Deployment and continuing service ownership

[Download the matching notebook](/downloads/19-01-concepts.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Study workspace](../../STUDY-WORKSPACE.md)

## What you'll learn and why it matters

Read an HTTP service contract and identify what must persist after a restart. This helps Harbour plan for continuing use and support.

## Business context: Harbour

A notebook can run on demand. Deployment makes software available for other people or programs to use repeatedly. An endpoint is an address where a program accepts a particular kind of request. Follow what happens to settings and case records when the service restarts, and identify who keeps the service working.

Distinguish a running local application from an operated business service.

[Company and supply-chain context](../../HARBOUR.md) · [Module 19 business situation](../../reference/harbour-learning-journey.md#module-19)

## A running endpoint is the beginning of operation

An HTTP service receives requests through defined routes and returns responses with status codes and structured bodies. FastAPI supplies routing and input validation; Uvicorn runs the application server. The local service exposes health, scoped case reads and simulated review decisions. The generated API documentation provides a small interface for inspecting the contract without requiring a separate dashboard.

A request crosses several boundaries: network transport, identity resolution, input validation, business permission, state transition and response delivery. A successful response means the exercised path completed according to its implementation. It does not mean that the evidence was correct or the wider customer problem was resolved.

## Configuration belongs outside the source code

The service entry point loads COURSE_SERVICE_TOKEN from the local .env file and maps it to a fixed fictional manager principal. This is a local teaching arrangement. Generate a long random token locally, keep it out of notebooks and use it only for this application. The test suite uses clearly labelled dummy tokens and never reads a real credential.

Consider moving the service from one computer to another. The programme still needs to know which credential it accepts and where it keeps case records. Keeping those settings outside the source code lets each installation supply its own values. The credential helps the service check requests. It does not preserve the database or decide who responds to a failure.

A production service normally needs a managed identity and secret lifecycle, including revocation, rotation and auditable access. Environment variables are a delivery mechanism, not a complete secret-management programme. A token should not be logged simply because a request failed.

## Persistence changes the deployment choice

The local application stores its SQLite database under outputs. Restarting on the same machine with that directory preserves state. An ephemeral container filesystem may disappear on replacement. Several independently scaled instances cannot assume they share the same local file. A deployment must therefore choose appropriate persistent storage and define concurrency, backup and restore behaviour.

Suppose Harbour adds a field to store the policy version used for a review. How will tomorrow's software read cases saved yesterday? A **migration** changes the stored records or their layout so the software can use them. Before releasing the change, try opening an old case with the new software. Also ask whether the earlier software could read a case written since the change if the team had to switch back. The teaching store creates its initial layout. Planning that transition is a deployment exercise.

## Decide what the host should do

A managed container host keeps a process running behind a network boundary. A serverless request handler changes process lifetime, startup and timeout assumptions. A managed agent runtime may add execution and identity services. Evaluate these against the actual workload rather than assuming a named platform is automatically a better design.

The course reading website is static and can be hosted on Netlify. That website supplies notes and downloads. It does not run the Python backend or keep case state. Deploying the reading site and deploying the teaching application are separate operations with different operating responsibilities.

## Release and recover deliberately

A release should identify the code version, dependency lock, model and instruction versions, database compatibility, test results and configuration requirements. Readiness checks should exercise necessary dependencies without exposing secrets. Liveness answers whether the process is responding; readiness answers whether it should receive work. A health endpoint returning ok is only as meaningful as its checks.

Use a small initial population and retain a route back to a known working configuration. A rollback can prevent new bad decisions while leaving earlier consequences to reconcile. Record which version handled each case so an incident can be scoped. Local HTTP tests and startup checks are provided here; cloud deployment, load capacity, backup restoration and real identity-provider integration require separate execution evidence.

## Practical activity: Read an HTTP contract before starting the server.


### Predict and follow the values

Which method submits a draft-preparation request?

```python
routes=[("GET","/health","public liveness"),("GET","/cases/H-17","scoped read"),("POST","/cases/H-17/drafts","model-backed draft"),("POST","/cases/H-17/decisions","authorised simulated decision")]
for route in routes:print(route)
```

A route pairs an HTTP method with a path. Read each pair as an action on a resource. GET on the health path asks whether the process responds. POST on the decisions path submits work that may change a case. The method and the path together tell you which handler receives a request.

### Complete the exercise

**Worked answer.** POST. A read and a command have different contracts even when both return JSON.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Design two requests for a case, one that reads it and one that submits a draft task. Say what must survive restarting the service.

Record your answer before checking the solution.

### Worked solution for the new case

Use GET for the read and POST for submission. Case state and decisions need persistence, while environment settings and credentials must be supplied securely when the process restarts.

## What to remember

An endpoint receives a particular request. Reading a record differs from issuing a command. Configuration and stored case state have different jobs.

## What this means for the business process

Assign someone to manage credentials and someone to restore case data, with a clear handover if roles differ. Verify that the deployed service can support the intended case journey after a restart.

For the research behind this design choice, read [Implementation extends beyond launch](../../reference/research/04-implementation.md#implementation-extends-beyond-launch).

## Next lesson

The next workshop sends authenticated requests and checks what the service returns before allowing a case read. [Lesson 19.2: Exercise authenticated HTTP routes](02-code-workshop.md).
