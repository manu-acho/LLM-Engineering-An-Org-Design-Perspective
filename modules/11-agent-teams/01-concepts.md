# Lesson 11.1: Roles, tasks and dependencies in an agent team

[Download the matching notebook](/downloads/11-01-concepts.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Next lesson](02-code-workshop.md)

## What you'll learn and why it matters

Describe roles, tasks and dependencies in an agent team. Learn to draw the division of work around evidence needs before choosing how to organise it.

## Business context: Harbour

Imagine one specialist checking dispatch and another checking the delivery report. A role specifies the kind of contribution expected; a task asks for a particular piece of work. A dependency appears if one task needs another task's result. Draw those relationships for the case before deciding who or what should coordinate the work.

Distinguish shared-resource, sequential and reciprocal dependencies in the investigation.

[Company and supply-chain context](../../HARBOUR.md) · [Module 11 business situation](../../reference/harbour-learning-journey.md#module-11)

## Dividing an investigation

Harbour separates a difficult delivery case into evidence gathering, policy interpretation and response preparation. Instead of writing one large prompt, the team defines a specialist for each contribution. This may make instructions clearer. It also creates a new problem: how do the contributions fit together?

Frameworks can describe agents, tasks and the process connecting them. This module examines the division and integration of specialist contributions through a transparent dependency graph. The local implementation needs no team framework or paid provider; framework choice comes after the work relationships are understood.

## An agent role is a configuration

An agent configuration can describe a role, goal, background instructions, model and tools. “Researcher” helps express the intended contribution. The name does not supply expertise or independent knowledge by itself. Two differently named agents can use the same model and repeat the same misconception.

The warehouse specialist can read the dispatch record without waiting for the policy specialist. A third task that combines both reports must wait for both. That is the division of work. The next design question is what the combined report should do if one specialist returns nothing or the two reports use “received” differently.

A **task** describes work to be done and the output expected. The task may specify which agent handles it, which earlier results it needs and where the result should be written. Separating agent and task lets a reusable capability serve several activities without making every activity a new software persona.

A **crew** brings agents and tasks together under a process. It is useful to ask what the program actually schedules rather than imagining a human team with all its informal coordination already present.

## Sequential and hierarchical processes

A **sequential process** arranges tasks in an order. Evidence is prepared before a report is written. In the sequential Harbour run, the program obtains an evidence contribution and a policy contribution before asking the coordinator for a brief.

A **hierarchical process** introduces a manager agent to coordinate work. For example, a manager agent might choose which specialist to consult next after reading the first result. Inspect who makes that choice. A coordinator that always runs after two fixed steps is following a schedule, even if its prompt gives it the title of manager.

The [CrewAI process documentation](https://docs.crewai.com/en/concepts/processes) explains the distinction. When the required sequence is stable, a fixed process can make dependencies easier to see. Model-managed allocation adds flexibility but also requires evaluating whether the manager obtains and integrates the necessary contributions.

## Task context is an information boundary

A task can name earlier tasks as its **context**. At Harbour the coordinator receives the accepted evidence and policy contributions. Trace which sources a specialist can see and what survives when the specialist hands its findings to the coordinator.

A dependency graph describes these relationships: each task is a node, and an arrow means that one needs something from another. A **directed acyclic graph**, or DAG, has arrows with no route back to the starting task. It can represent a staged process. A revision loop is a different structure and needs an explicit policy for returning work.

More context is not always better. Passing a report rather than its supporting records may hide uncertainty. Passing every file may expose unrelated information and overwhelm the next prompt. Choose what the task needs, including evidence for checking its predecessor's claims.

## Configuration files are part of the program

Some frameworks store role and task descriptions in **YAML**, a text format for nested settings. Indentation groups fields. A placeholder such as `{requirements}` is filled with supplied input. A small change to task wording can alter what information is considered, which output is expected or when work is treated as complete.

The Harbour implementation expresses the roles in Python. Its team function passes either “evidence” or “policy” to the specialist function. That choice selects the records supplied and the source IDs the reply may cite. If you change a role description, rerun a case in which the two specialists need different evidence.

## Expected output is not verified output

A task field saying “tested code” expresses a requirement. It does not prove that tests ran or that they addressed the important failure cases. Similarly, a structured record validates its fields without confirming that the research behind them is sound.

A team can run generated code in an isolated environment. **Isolation** limits where an operation runs and what it can access. It is distinct from correctness: a safely isolated program can still calculate the wrong result. It is also distinct from business permission: a test passing does not authorise publication or use of confidential records.

## Compare another division of work

One model with a clear staged prompt may be sufficient for a small evidence-to-brief task. A deterministic program may perform calculations and formatting more reliably. Several agents become useful when specialised instructions, tools or context boundaries improve the task enough to justify coordination overhead.

**Check:** A diagram has four boxes labelled researcher, analyst, manager and reviewer. What additional information would you need to describe its actual control flow and independence? Include models, task dependencies, evidence access, evaluation and authority.

## Continue the module

The [complete module route](README.md) continues into the technical mechanism, [source walkthrough](05-source-walkthrough.md) and [completed organisational design case](06-design-lab.md). Use those lessons to carry this introduction into a fuller implementation and business decision.

## Read the organisational connection

Agent role names do not establish independence among the tasks they perform. The research chapter explains [interdependence](../../reference/research/01-organisation-design.md#dependencies-before-departments).

## Practical activity: Read a dependency graph as a proposed division of work.


### Predict and follow the values

Which two contributions must precede compare?

```python
from ai_orgdesign.labs.m11 import order_tasks
tasks={"records":[],"policy":[],"compare":["records","policy"],"review":["compare"]}
print(order_tasks(tasks))
```

Read the value beside each task as its prerequisites. Empty lists let records and policy work begin independently. “compare” needs both, and “review” depends on compare. A valid order must respect those links. More than one order can be valid when the two initial tasks are ready together.

### Complete the exercise

**Worked answer.** records and policy must both be available. The graph does not establish that people accepted those responsibilities.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Draw dispatch and customer evidence tasks feeding a comparison, then add issuance of an approved remedy.

Record your answer before checking the solution.

### Worked solution for the new case

Both evidence tasks feed comparison. Issuance needs a separate approval downstream. The technical dependency chart shows needed inputs but permission still needs an explicit rule.

## What to remember

A role describes a type of contribution. A task specifies a piece of work. A dependency says which result another task needs before it can proceed.

## What this means for the business process

Start with the actual evidence requirements for the brief. Give a specialist a separate task where it adds a distinct contribution, and budget time to integrate its output.

For the research behind this design choice, read [Identify what depends on what](../../reference/research/02-coordination.md#identify-what-depends-on-what).

## Next lesson

The next workshop turns the dependency map into a schedule and checks what can start immediately. [Lesson 11.2: Schedule tasks through their dependencies](02-code-workshop.md).
