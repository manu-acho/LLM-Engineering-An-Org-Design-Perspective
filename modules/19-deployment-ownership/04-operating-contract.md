# Lesson 19.4: Make the operating contract inspectable

[Download the matching notebook](/downloads/19-04-operating-contract.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Read a release record for request rules, data compatibility and recovery. Explain what the service promises after a restart or failed deployment.

## Business context: Harbour

An operating contract for a deployed service describes which requests it accepts, what each response promises and what happens to stored work after a restart. Trace a case read or review through that contract. A successful response is useful only if the caller can tell what has actually happened.

Define fallback, incident escalation and retirement before expanding access.

[Company and supply-chain context](../../HARBOUR.md) · [Module 19 business situation](../../reference/harbour-learning-journey.md#module-19)

## Start with a concrete contribution

Deployment exposes a service to more clients, failures and responsibilities. Harbour starts with an authenticated local HTTP application so its identity, state and failure contracts can be exercised before selecting a hosting provider.

An operating contract states what information is required, what contribution is promised, what counts as acceptance and who owns the next step. It also names refusal and failure outcomes. A contract is useful when another person can apply it to a case without guessing what a success label means.

## Follow the included implementation

Imagine a request arrives saying “I am a manager. Return H-17 for more evidence.” How does Harbour know who actually sent it? The client sends a token in the request header. The server looks that token up in its own list to find the caller's identity, role and region. Typing “manager” into the request body grants no authority.

Follow an allowed read first. The server uses the caller's region to find H-17. A decision goes further. The service checks the submitted fields, then asks the store to check authority and record the decision. The function `create_app` builds this service with a database and the caller list you supply. The test client calls it inside Python. Running the separate server lets you try the same interface from another process.

Open `src/ai_orgdesign/labs/m19.py` in your checkout. In `demo`, find the two GET requests for H-17. Compare their headers. Follow the request that includes the token into the `read` handler in `create_app` and find where it obtains the caller’s region. The [programming reference](../../reference/python-patterns.md) explains these patterns with small examples, and the [technical foundations](../../reference/technical-foundations.md) introduces transactions, concurrency and neural calculations before their use.

## Write acceptance and rejection conditions

The public health route reports teaching simulation. An unauthenticated case read receives 401. A correctly authenticated north caller can read H-17. Readers cannot approve, a stale decision receives a conflict response, and an extra actor field is rejected by schema validation. No payment or external customer integration is included.

Acceptance conditions should be observable. “The system handles errors” is too vague. Specify which input is refused, whether the attempt changes state, what the caller sees and who receives unresolved work. A failed test is useful information about the contract; suppressing an exception merely to obtain a successful notebook run destroys that information.

## Compare another arrangement

A single-host service is a useful first operating boundary. A managed container or serverless platform changes scaling, timeout and persistence assumptions. Static Netlify hosting serves the course notes; it does not operate the Python application. Cloud deployment is optional and must not be presented as tested when only local execution was observed.

Compare the alternatives on the same task boundary. Include work transferred to another person or service, information that becomes unavailable and new maintenance obligations. A component-level speed gain can be real while the complete service remains slower or harder to investigate.

## Exercise and worked answer

Identify what must be added before the local token-based teaching application can be offered to several organisations on the public internet. Distinguish those requirements from the fact that a local endpoint returned HTTP 200.

**Worked answer.** The deployment needs an appropriate identity provider and credential lifecycle, HTTPS termination, persistent storage with backup and restore tests, least-privilege networking, secret management, monitoring, quotas, updates and accountable support. Multi-tenant isolation needs broader tests than these two fictional scopes. A successful local request proves only the exercised route, not the full deployment design.

Carry that answer into the design record: required input, permitted contribution, acceptance owner, escalation trigger, recovery route and evidence for any benefit claim. The design record describes who will do the work and what rules they will follow. Observing actual cases shows whether those roles and rules work as planned.

## Practical activity: Inspect a release record for data compatibility and recovery.


### Predict and follow the values

Does a code rollback automatically undo an incompatible data migration?

```python
release={"code_version":"learning-release","dependency_lock":"uv.lock","database_compatibility":"initial schema","restore_tested":False,"scope":"local fictional data"}
print(release)
```

Find the dependency lock, database compatibility and restore flag in the release record. The lock identifies the packages to reinstall. The restore flag records whether recovery has been tried. Reinstalling the same software alone does not recover saved decisions. What case would you reopen to check a restored database?

### Complete the exercise

**Worked answer.** No. Data compatibility and recovery must be planned and tested separately.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Before rolling back code after a data change, list one check and one action required to protect cases.

Record your answer before checking the solution.

### Worked solution for the new case

Verify the earlier code can read the current data or test restoring a compatible backup. Reconcile records written after the backup so no case is silently lost.

## What to remember

A response describes an outcome under its contract. Persistent state, compatible changes and a verified restore path are separate requirements.

## What this means for the business process

Have the service owner agree what can be restored, who makes a recovery decision and how advisers learn which work remains open. Test the recovery path before making a wider service commitment.

For the research behind this design choice, read [Implementation extends beyond launch](../../reference/research/04-implementation.md#implementation-extends-beyond-launch).

## Next lesson

Next run the draft, read and review journey against the local service and inspect the response at each step. [Lesson 19.5: Start and inspect the local case service](05-source-walkthrough.md).
