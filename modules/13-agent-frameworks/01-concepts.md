# Lesson 13.1: Compare frameworks by the work they help you organise

[Download the matching notebook](/downloads/13-01-concepts.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Next lesson](02-code-workshop.md)

## What you'll learn and why it matters

Distinguish a model, framework, protocol and application. This gives Harbour a way to compare frameworks by the work each one takes on.

## Business context: Harbour

Two versions of the same brief can use the same model while organising their steps differently. A framework supplies reusable ways to run application work; a protocol sets rules for systems to communicate; an adapter translates between interfaces. Follow one input and output through each version so the comparison is about what the software actually does.

Separate the framework’s execution facilities from Harbour’s business acceptance contract.

[Company and supply-chain context](../../HARBOUR.md) · [Module 13 business situation](../../reference/harbour-learning-journey.md#module-13)

## The same goal, different machinery

Harbour has teams experimenting with different agent frameworks. One prefers Google ADK, another Pydantic AI, and a third wants a TypeScript implementation. They all demonstrate a worker that reads a task, creates steps, writes an output and marks the task complete.

A useful comparison holds the task reasonably stable and inspects the differences in execution, context, tool access, state and recovery. A popularity list or a count of successful demonstrations cannot tell Harbour which design fits its operating requirements.

In the local comparison, start with H-17 and the north region. Plain Python and a LangGraph workflow can both return the recorded difference and a review status. Compare those fields before considering what the extra framework machinery buys the team.

## Separate model, framework, protocol and application

A **model** generates predictions or text. A **framework** supplies reusable machinery for tools, loops, messages and other runtime behaviour. A **protocol** defines how components exchange particular kinds of requests and responses. An **application** combines those parts with a user-facing purpose and operating controls.

In a draft-brief service, the model writes text. The framework can run a lookup and then pass its result to the next step. A protocol can define how the lookup request and response are exchanged. Harbour's application decides which case the caller may see and shows the answer to the adviser. Changing how requests travel should not change the case access rule.

Changing the framework does not necessarily change the model. Two frameworks can call the same model with different prompts or tool descriptions, producing different results for reasons unrelated to the framework's scheduler. Likewise, a protocol can connect components built with different frameworks without making their business meanings agree.

Keep these variables separate when comparing results. Record model and prompt versions, source access, task definitions, iteration limits and the way success is assessed.

## What an adapter does

An **adapter** translates between interfaces. Suppose one framework returns `result.output` and another produces messages whose last item contains the answer. An adapter can convert both into an application record such as `status`, `text` and `source_ids`.

That common shape helps the application use either implementation. It does not guarantee identical semantics. A result labelled `done` may mean a final answer was generated, a file was written or a recipient accepted the work. Define the common contract before treating workers as interchangeable.

This is the same representation problem encountered in Module 5's retrieval sources, now applied to runtime results.

## A shared board provides a coordination mechanism

SQLite is a database stored in a local file. A task board can represent goals and steps with parent identifiers, statuses and results. This module implements a smaller case contribution in plain Python and LangGraph; durable review state is implemented in Module 12.

A database can coordinate access to records, but individual statements still need the right conditions. An unconditional update to `in_progress` records a claim without necessarily preventing another worker from claiming the same task. A stronger claim operation can update only a still-pending record and check whether it succeeded.

Suppose a reviewer returns a case for more evidence. Harbour wants the new case status and the record of the decision to be saved together. If the database fails halfway through, saving only one would leave the next reviewer guessing. A **transaction** lets the database commit the grouped changes together or undo them together. An email sent outside the database is a separate action. To find out whether the adviser received it, you need evidence from the sending system.

## Agent-to-agent communication

**A2A**, or Agent2Agent, supplies a protocol for communicating with remote agents. For example, a Harbour assistant could ask a separately operated translation service to translate a customer's report. An agent card would describe the remote service. This is a design option. The local comparison in this module runs inside Python.

A2A concerns communication between agent services. MCP, developed in Module 14, concerns interfaces to tools and context. They can be used together. Neither protocol establishes that one business unit has a mandate to act for another. The [A2A overview](https://a2a-protocol.org/latest/topics/what-is-a2a/) explains the communication scope; business ownership and service agreements remain application and organisational choices.

A direct function call may be simpler inside one application. A remote service interface becomes useful when the components need separate deployment, ownership or interaction across boundaries. It adds network failure, compatibility and access questions that a local call does not have in the same form.

## What the comparison should include

| Question | What to inspect |
|---|---|
| How does a run begin and end? | Invocation, event stream, stopping conditions |
| What does a tool expose? | Input schema, execution path, returned result |
| Where is state stored? | Session, checkpoint, database, file or remote service |
| How is authority applied? | Identity, scope, approvals and execution checks |
| What happens on failure? | Timeouts, partial results, retries and recovery ownership |
| How is completion established? | Self-report, file check, tests, receipt or recipient acceptance |
| Can the team maintain it? | Skills, debugging, compatibility and operating responsibilities |

A framework that produces a promising output but cannot fit the organisation's approval or recovery requirements is not yet a suitable deployment choice. A more elaborate framework is not inherently more useful than a small, inspectable loop.

## A comparison is an experiment

Use representative cases, including ambiguous and failing ones. Keep the relevant conditions consistent and record unavoidable differences. The course examples are a source of implementation patterns, not benchmark evidence that one framework is best for every organisation.

**Check:** Two workers both finish the translation task. One validates a written file; the other only returns a completion sentence. What additional checks would make their outcomes comparable? Explain why standardising the result dictionary is necessary but insufficient.

## Continue the module

The [complete module route](README.md) continues into the technical mechanism, [source walkthrough](05-source-walkthrough.md) and [completed organisational design case](06-design-lab.md). Use those lessons to carry this introduction into a fuller implementation and business decision.

## Read the organisational connection

Framework selection should consider local data, roles, controls and maintenance requirements. The research chapter explains [fit and misfit](../../reference/research/04-implementation.md#six-kinds-of-misfit).

## Practical activity: State invariants independently of a framework name.


### Predict and follow the values

Should changing the runtime silently change remedy authority?

```python
contract={"same_case":True,"source_ids_retained":True,"uncertainty_retained":True,"remedy_authority":"manager"}
print(contract)
```

Read the contract as promises an implementation will be checked against. A true value attached to “source IDs retained” is a requirement written by the author. To verify it, take one ID from the input and find it in the actual returned contribution. Do the same for a piece of uncertainty, which can disappear even when the number survives.

### Complete the exercise

**Worked answer.** No. The business contract should remain explicit across implementations.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Compare simple Python with a framework for a workflow that must resume tomorrow. Specify one test that applies to both.

Record your answer before checking the solution.

### Worked solution for the new case

Require both to save and reopen the same proposal revision and preserve uncertain quantities. Choose the implementation whose persistence and support fit the work.

## What to remember

The model supplies generated output. Frameworks help run the work, protocols connect components, and the application defines the service and its controls.

## What this means for the business process

Choose a framework against actual requirements such as persisted review or failure recovery. Consider who will maintain the added machinery and which conditions a simpler application could already meet.

For the research behind this design choice, read [Six kinds of misfit](../../reference/research/04-implementation.md#six-kinds-of-misfit).

## Next lesson

The next workshop runs a common contribution in ordinary Python and LangGraph so the comparison has concrete results. [Lesson 13.2: Run the same task in Python and LangGraph](02-code-workshop.md).
