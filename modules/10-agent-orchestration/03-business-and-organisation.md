# Lesson 10.3: A software handoff is not accepted ownership

[Download the matching notebook](/downloads/10-03-business-and-organisation.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Previous lesson](02-code-workshop.md) · [Module route](README.md)

## What you'll learn and why it matters

Distinguish sending a handoff from having someone accept it. The goal is to design a transfer that leaves a clear owner even when the receiving team is busy.

## Business context: Harbour

A manager agent can finish sending a referral while the receiving team has not agreed to take it. Distinguish sending a message from accepting ownership. Identify what the receiving team needs, how it indicates acceptance and who follows up if no one accepts.

Decide who accepts or returns incomplete work at the customer-service-to-investigation boundary.

[Company and supply-chain context](../../HARBOUR.md) · [Module 10 business situation](../../reference/harbour-learning-journey.md#module-10)

## The manager agent reports success

**Fictional case.** Harbour's coordinator retrieves evidence and asks a finance specialist to recommend a response. The application records a handoff. Customer service assumes finance now owns the case. Finance regards the specialist as an advisory tool and expects customer service to continue. The customer hears nothing.

Both teams can be acting consistently with their own understanding. The problem is the meaning attached to the transition. A runtime handoff changed the active model configuration. It did not necessarily create an accepted obligation in a human service.

## Begin with the dependency

The [coordination review](../../reference/research/02-coordination.md) encourages us to specify what a receiving activity needs. Finance may need an identified order, an evidence comparison, a policy reference and a record of the customer's request. A free-form summary may omit a required condition even when it is easy to read.

Define the handoff as a contract about information and responsibility. State who submits, who accepts, what counts as usable evidence, when a response is due and where rejected cases go. “Sent to finance” and “accepted by finance” need different statuses if acceptance matters.

This makes an engineering decision visible. Does the main assistant call finance as a helper and retain the case, or transfer an ongoing conversation to a specialist service? The organisational answer should shape the runtime choice rather than being inferred from it afterwards.

## A manager name does not confer management authority

In the [decision-theory review](../../reference/research/03-decisions.md), decision premises and authority are different from merely producing a recommendation. A manager agent can select sources, frame alternatives and choose which specialist output to emphasise. Those are influential choices. It still cannot confer legitimate approval on itself by returning a field called `approved`.

The workshop separates evidence collection from authorisation. In a real organisation, the authorisation rule also has an owner. Who can change the permitted category, the threshold or the list of approvers? Repeated exceptions should reach someone able to revise a bad rule, not only individual reviewers asked to work around it.

Consider a model-based checker that declares an email professional. That may help communication quality. It does not establish that the organisation should make the proposed commitment, contact that recipient or use those records. Quality checks must be connected to the decisions they actually support.

## Parallelism redistributes work and waiting

The [organisation-design review](../../reference/research/01-organisation-design.md) asks whether task division and integration fit together. Running evidence searches in parallel can reduce elapsed collection time. It can also produce more drafts than reviewers can inspect, shifting the bottleneck downstream.

Measure role-specific work as well as service speed. A coordinator that returns in seconds may create several minutes of reconciliation for finance. Duplicate requests can make a receiving team do the same investigation twice. More components are useful only where their contributions and integration costs justify them.

A simpler design might gather two records in code and ask one model to draft a clearly bounded brief. It may be preferable to a manager that decides whether required checks deserve to be performed on each run.

## Design for a missing or disputed result

The [enterprise-systems review](../../reference/research/04-implementation.md) broadens fit beyond feature availability. A technically successful handoff can fit local roles poorly. For example, the assigned reviewer may lack warehouse access, or the proposed response deadline may be impossible for the night shift.

Build the exception path alongside the normal one. If policy retrieval fails, who owns the waiting case? If reviewers disagree, who can resolve the category? If an approval expires, who requests a new review? These arrangements are part of implementation, not cleanup work after a demo.

## Follow use beyond the trace

The [technology-and-organisation review](../../reference/research/06-technology-in-practice.md) distinguishes a possible action from its actualisation. A trace showing a finance specialist was called establishes a software event. To investigate whether the new handoff works, follow accepted cases, rejections, informal clarifications and delayed responses over time.

A reviewer may technically have a challenge button but no time or evidence to use it. The possibility of meaningful review depends on that person's working conditions. Counting approvals without investigating those conditions leaves several explanations open.

## Apply the idea

Harbour reports a 40% reduction in preparation time, but finance rejects a quarter of submissions and customer response time is unchanged. Would you add a better manager model, change the required evidence, redesign acceptance or reduce the scope of the service?

A defensible answer first identifies why cases are rejected and whether the comparison involved similar cases. An apparent model failure might be a missing source reference. An apparent adoption failure might be a legitimate refusal to accept unsupported work. The intervention follows the diagnosis.

**Try it:** Draw five statuses: evidence pending, draft ready, submitted, accepted and resolved. For each transition, name the responsible role, required evidence and confirmation record. Mark where the coordinator remains accountable for following up, even if another agent has produced an answer.

## Continue the module

The [complete module route](README.md) continues into the technical mechanism, [source walkthrough](05-source-walkthrough.md) and [completed organisational design case](06-design-lab.md). Use those lessons to carry this introduction into a fuller implementation and business decision.

## Read the organisational connection

Routing makes assignment visible without establishing accepted ownership. The research chapter explains [mechanisms and conditions](../../reference/research/02-coordination.md#mechanisms-and-conditions).

## Practical activity: Require acceptance by a receiving role, not just successful delivery.


### Predict and follow the values

Has a receiving team accepted this contribution?

```python
handoff = {"transport":"delivered","accepted_by":None,"case_owner":"operations"}
print(handoff)
assert handoff["accepted_by"] is None
```

The message has reached its destination, the acceptance field is empty, and operations remains the case owner. Trace those three fields as if a warehouse specialist went off shift before reading the message. Which value could a transport log update, and which would require acknowledgement from the person receiving the work?

### Complete the exercise

**Worked answer.** No. Delivery and accepted ownership are separate events.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Independent Harbour design record

Harbour can separate preparation into an evidence contribution and a policy contribution. The investigator then needs a combined account that preserves both. Sending two fluent outputs to another component does not establish that they refer to the same case or are usable for the next task.

**Task:** Define one handoff contract, its acceptance owner and the route for wrong-case, missing-source or conflicting contributions.

Before reading the worked direction, write a short response covering: the affected customer or receiving team; the evidence and work needed across functions; and one condition that would make the proposed arrangement unsuitable. State any additional fictional assumption rather than treating it as a supplied fact. Use the course workbook or a personal copy of this notebook.

### Worked direction for comparison

The receiver checks case identity and permitted sources before relying on the result. Contradictory accounts remain explicit. Integration work needs an owner and time; creating another specialist does not remove that work.

Other arrangements can be defensible. Check that the proposal names who accepts the work, preserves unavailable evidence and distinguishes technical execution from a business outcome.

## Research extension: examine the wider arrangement

[Process architecture](../../reference/research/09-process-architecture.md#process-model-workflow-and-performed-work). The orchestration graph represents selected implementation steps. State which customer activities and responsibilities remain outside that graph.

## Apply it to a new case

An operations team receives a valid referral but lacks labour to accept it today. Who owns the case while it waits?

Record your answer before checking the solution.

### Worked solution for the new case

Keep existing ownership until acceptance. Record the pending state and invoke the agreed escalation or alternate recipient if the transfer is overdue.

## What to remember

A message can arrive without the recipient agreeing to act. An agent named manager has only the authority the service has assigned it.

## What this means for the business process

Keep a named owner while a referral is pending. Let the receiving team accept it or return it with a reason, and set an escalation for overdue transfers. A delivery event alone cannot tell Harbour who is doing the work.

For the research behind this design choice, read [A worked handoff design](../../reference/research/02-coordination.md#a-worked-handoff-design).

## Next lesson

The next lesson gives the handoff named fields and shows how to use a trace to find which checks took place. [Lesson 10.4: Structure the contribution and read the execution trace](04-structured-results-and-traces.md).
