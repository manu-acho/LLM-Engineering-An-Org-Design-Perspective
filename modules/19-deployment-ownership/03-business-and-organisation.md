# Lesson 19.3: Design the work, responsibility and learning

[Download the matching notebook](/downloads/19-03-business-and-organisation.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md)

## What you'll learn and why it matters

Prepare an operating handover and trace an incident from symptom to recovery. Harbour needs a named service owner and a way to keep case work moving during a fault.

## Business context: Harbour

Imagine the service stops returning cases on Monday morning. The support team needs to know where to check, who can restore it and who tells advisers what to do meanwhile. Work through those decisions as part of the handover rather than assuming that releasing the software settles them.

Assign continuing service, case and source ownership after a release.

[Company and supply-chain context](../../HARBOUR.md) · [Module 19 business situation](../../reference/harbour-learning-journey.md#module-19)

## Operation needs an owner after release

A project team can produce a working service while leaving responsibility after release unclear. Harbour therefore names who handles an unavailable source, an incorrect brief, a pending decision, a database restore and a disputed customer outcome. One person can hold several roles in a small pilot, but the responsibilities should still be visible.

The [implementation chapter](../../reference/research/04-implementation.md) distinguishes installation from organisational adjustment and benefit. Deployment changes the technical availability of the service; recurrent use may reveal new coordination work and misfit. Go-live is therefore a point in the inquiry, not the outcome measure.

## Prepare a handover that supports action

A useful handover includes the service purpose and exclusions, a dependency map, configuration and release identities, recovery steps, known limits, open issues and escalation contacts. It should let another operator answer a concrete incident question without reconstructing the development chat.

For the local teaching application, an operator can start the server, inspect health, authenticate a scoped read and run the tests. The database lives under outputs and is not a managed backup. A future hosted version needs a persistent store and a tested restore procedure before it can promise continuity. The absence of these facilities is a scope limit, not a hidden operational assumption.

## Work an incident from symptom to recovery

Assume the application responds but all policy lookups fail. A process-level health check may remain green while the service is not ready for its intended task. The operator should stop unsupported work, preserve pending cases and tell the case owner what is unavailable. Retrying every request without a limit can worsen the dependency failure.

Next identify the relevant version, affected interval and cases. Restore the dependency or select a known working configuration. Then reconcile work that may have completed without an acknowledgement. A restart can repair availability while leaving duplicate or incomplete business actions unresolved.

## Avoid transferring invisible work

An automated service can shift troubleshooting to users, record owners or an understaffed support team. Include that effort in the operating design and benefit comparison. A low engineering maintenance estimate is incomplete if investigators spend substantial time interpreting ambiguous failures.

Conversely, some initial support work can build a shared understanding that improves later use. Routine dynamics suggests examining repeated performances and retained adjustments rather than assuming either permanent burden or inevitable learning. The [routines chapter](../../reference/research/05-routines.md) explains the theoretical basis and evidence needed for such interpretations.

## Worked release decision

Harbour permits a local learning release with fictional data and a fixed principal mapping. A public customer-facing release requires additional evidence about identity, hosting, persistence, recovery, security and service capacity. The release record separates completed local tests from these unexecuted conditions.

The decision also specifies retirement. When a source or model becomes unsupported, the owner must decide whether to replace, narrow or withdraw the contribution. Preserve required case records and provide an alternative route for pending work. Continuing ownership includes the possibility of stopping a service whose contribution no longer justifies its operating burden.

## Practical activity: Distinguish a process health response from a service outcome.


### Predict and follow the values

Does the responding process establish readiness for policy-supported work?

```python
evidence={"process_responds":True,"policy_source_available":False,"customer_resolved":False}
print(evidence)
```

Read the evidence record as three questions an incident lead might ask. Is the process responding? Is the policy source available? Is the customer case resolved? Only the first is true here. Identify which check could still return a healthy response while investigators are unable to finish their work.

### Complete the exercise

**Worked answer.** No. Readiness must account for the dependencies required by the declared task.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Independent Harbour design record

An investigation service used beyond one developer needs support, access management, change windows and a way to handle outages. Harbour’s business customers still need a response when the model or application is unavailable. Finance must not lose its review boundary because an endpoint is reachable.

**Task:** Write a service acceptance record covering users, owner, support hours, access, rollback, fallback and unresolved deployment requirements.

Before reading the worked direction, write a short response covering: the affected customer or receiving team; the evidence and work needed across functions; and one condition that would make the proposed arrangement unsuitable. State any additional fictional assumption rather than treating it as a supplied fact. Use the course workbook or a personal copy of this notebook.

### Worked direction for comparison

Keep a usable manual investigation route and a named business owner alongside technical support. Local HTTP checks demonstrate selected contracts; hosting, real identity integration, backup restoration and load capacity need separate evidence before a live business release.

Other arrangements can be defensible. Check that the proposal names who accepts the work, preserves unavailable evidence and distinguishes technical execution from a business outcome.

## Research extension: examine the wider arrangement

[Infrastructure and standards](../../reference/research/07-infrastructure-and-standards.md#growth-requires-more-than-an-open-interface). A release enters an installed base. Track which prompt, schema, source and policy versions coexisted, including maintenance work outside the deployed service.

## Apply it to a new case

The process health check passes while the policy source is unavailable. Write the support alert and the instruction to advisers.

Record your answer before checking the solution.

### Worked solution for the new case

Report the policy dependency failure even though the process responds. Use the manual lookup or review route and avoid treating affected drafts as policy-supported.

## What to remember

A health response may only show that a process is running. Readiness depends on the services and records required to do the declared work.

## What this means for the business process

Define what support should check when case retrieval fails, who can restore it and who tells advisers how to handle cases meanwhile. Include that manual path in the handover.

For the research behind this design choice, read [Implementation extends beyond launch](../../reference/research/04-implementation.md#implementation-extends-beyond-launch).

## Next lesson

The next lesson writes these expectations into an operating and release contract that can be tested. [Lesson 19.4: Make the operating contract inspectable](04-operating-contract.md).
