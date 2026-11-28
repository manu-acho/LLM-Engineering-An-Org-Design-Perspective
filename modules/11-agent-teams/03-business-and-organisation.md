# Lesson 11.3: An agent team needs integration, not just role names

[Download the matching notebook](/downloads/11-03-business-and-organisation.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Previous lesson](02-code-workshop.md) · [Module route](README.md)

## What you'll learn and why it matters

Explain why naming specialist roles creates an integration problem. Identify who can resolve conflicting contributions and what gives them that authority.

## Business context: Harbour

Giving agents titles such as “warehouse specialist” and “manager” divides work on paper. Integration is the work of bringing their separate results together so Harbour can resolve a case. Follow a disagreement from the two reports to the person who can settle it. The software's reporting line does not grant that person or agent authority on its own.

Examine how departmental priorities and acceptance duties affect team performance.

[Company and supply-chain context](../../HARBOUR.md) · [Module 11 business situation](../../reference/harbour-learning-journey.md#module-11)

## Harbour draws an organisation chart of agents

**Fictional case.** Harbour replaces one general assistant with an evidence researcher, policy analyst, service manager and quality reviewer. The diagram resembles a department. Early demonstrations look more thorough because every case produces several reports.

But report length is not the operating goal. The important questions are whether the contributions are useful, whether contradictions are resolved and whether someone can act on the result. A team of prompts can reproduce a poorly integrated process as easily as a well-designed one.

## Differentiation creates an integration problem

The [organisation-design review](../../reference/research/01-organisation-design.md) explains differentiation, dividing work into specialised contributions, and integration, reconnecting them. Specialisation is useful when the differences matter: a policy task may need a different source set and output contract from an evidence-comparison task.

Each new boundary also needs an integration mechanism. How does the policy analyst see an unresolved factual conflict? Can the researcher revise a source interpretation after feedback? Who decides when the available evidence is insufficient? A strictly one-way sequence may be suitable for straightforward cases but poorly suited to repeated clarification.

This is why agent count is a weak design measure. Four agents do not imply four independent competencies or four accountable organisational roles. Describe what each contributes, which information it can inspect and how the result is checked.

## Technical hierarchy and accepted authority differ

The [decision-theory review](../../reference/research/03-decisions.md) helps examine the manager agent. Its instructions and tools may let it allocate tasks and select an output. That is technical control within a process. Whether the organisation should accept that selection is another question.

Define the manager's authority narrowly. It might request another search, reject a malformed draft or route a case to a human reviewer. It should not acquire the ability to change policy simply because its prompt says “senior manager”. The person or body accountable for the policy remains relevant.

A hierarchical runtime can be appropriate without imitating the employer's hierarchy. A sequential runtime can support work spanning several departments. Match the software process to dependencies rather than assuming that agent labels should mirror the organisation chart.

## A reviewer is not automatically independent

If the drafter and reviewer use the same source summary, both can miss the qualification removed during collection. If they use the same model and similar prompts, their errors may be correlated. A review agent can add useful criticism without supplying independent confirmation.

Define the evidence the reviewer receives. To challenge a factual claim, it may need original passages, source dates and counterexamples, not merely the final report. Separate factual support, policy compliance, communication quality and authority to act. One global “quality” score can hide which of these was actually assessed.

A business reviewer may also need authority to stop a case, request a correction and change a recurring bad rule. Without those rights, review risks becoming a repeated confirmation step.

## Task settings can stabilise a way of working

The [routines review](../../reference/research/05-routines.md) treats task templates and software outputs as artefacts that influence, but do not fully determine, recurrent work. A YAML task description can encode assumptions about what counts as complete, whose input is needed and which exceptions deserve attention.

When staff repair unusual cases outside the crew, those actions belong to the work. Investigate whether the formal task design should change, whether a bounded exception route is appropriate or whether the task is unsuitable for automated treatment. Do not train away every exception without understanding what it accomplishes.

The [enterprise-systems review](../../reference/research/04-implementation.md) adds the issue of local fit. A reusable crew may carry one department's categories into another. Reusing a framework can save engineering effort while still requiring changes to roles, source access and acceptance criteria.

## Make the relation between a feature and a useful action explicit

A source-bearing task output may enable a reviewer to check a claim, if that reviewer can open and interpret the sources. A required final report may help a receiving team, or it may obstruct urgent escalation when the evidence is incomplete. The [technology-and-organisation review](../../reference/research/06-technology-in-practice.md) directs attention to the actor, goal and conditions behind these possibilities.

The task graph is evidence of the represented design. Configured tools show selected capabilities. Repeated cases reveal whether people actually rely on the reports, repair them or bypass the process. Outcome comparisons are still needed before claiming improved service.

## Apply the idea

Suppose the new crew increases agreement between its drafter and reviewer, but staff make more corrections after customer contact. What would you investigate?

One explanation is that the internal checks are rewarding a shared interpretation rather than checking it against evidence. Another is that the crew is now handling harder cases. Compare case difficulty and examine the correction trail before deciding that another reviewer agent is the solution.

**Try it:** Build a contribution table for the four agents. For each, state its input, output, evidence access, rejection rights and human owner. Remove one agent and explain what would be lost. If the answer is only “another opinion”, specify what would make that opinion informative.

## Continue the module

The [complete module route](README.md) continues into the technical mechanism, [source walkthrough](05-source-walkthrough.md) and [completed organisational design case](06-design-lab.md). Use those lessons to carry this introduction into a fuller implementation and business decision.

## Read the organisational connection

Separating contributions creates a need for reintegration even when all roles use software. The research chapter explains [division and integration](../../reference/research/01-organisation-design.md#division-creates-a-need-for-integration).

## Practical activity: Inspect the integration relationships created by more specialists.


### Predict and follow the values

How many possible pairwise relationships are there among six participants?

```python
def possible_pairs(n):
    return n*(n-1)//2
print("Two participants:",possible_pairs(2))
print("Six participants:",possible_pairs(6))
```

For six participants, each could contact five others. Multiplying gives 30 directed choices. A conversation between A and B is the same pair as B and A here, so divide by two to get 15 pairs. This counts possible relationships. Measuring actual coordination work would also require observing which relationships people use and how often.

### Complete the exercise

**Worked answer.** Fifteen. This counts possible relationships, not measured coordination cost or a prescription that every pair must communicate.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Independent Harbour design record

Warehouse and policy questions may sometimes proceed independently, while a conclusion depends on both. A finance adjustment may require a manager’s decision first. Harbour needs to understand these task dependencies before expecting a team of agents to make investigations faster.

**Task:** Draw the investigation dependency map and identify which contributions can proceed concurrently and which must wait.

Before reading the worked direction, write a short response covering: the affected customer or receiving team; the evidence and work needed across functions; and one condition that would make the proposed arrangement unsuitable. State any additional fictional assumption rather than treating it as a supplied fact. Use the course workbook or a personal copy of this notebook.

### Worked direction for comparison

Independent source reads may overlap, but a remedy still depends on accepted evidence and authorised review. A disputed count may require discussion rather than another parallel call. Include reviewer and specialist capacity when comparing arrangements.

Other arrangements can be defensible. Check that the proposal names who accepts the work, preserves unavailable evidence and distinguishes technical execution from a business outcome.

## Research extension: examine the wider arrangement

[Process architecture](../../reference/research/09-process-architecture.md#process-architecture-connects-the-processes). Several collaborating agents do not automatically represent a complete business process. Trace shared orders, shipments and remedies across the surrounding teams.

## Apply it to a new case

A manager-labelled agent returns a confident opinion that conflicts with the warehouse record. Name who should reconcile it.

Record your answer before checking the solution.

### Worked solution for the new case

The case owner gets the competing sources and asks the warehouse or other source owner to verify them. A separately authorised person decides any remedy.

## What to remember

Differentiation divides work. Integration combines the contributions into something usable. A software hierarchy does not determine who is authorised to decide.

## What this means for the business process

Name who can reconcile warehouse and policy claims or refer the conflict. Give that person both sources and a way to ask for correction, rather than allowing a manager-labelled agent to settle the case.

For the research behind this design choice, read [Division creates a need for integration](../../reference/research/01-organisation-design.md#division-creates-a-need-for-integration).

## Next lesson

The next lesson reads a task configuration to see exactly which pieces of that division become rules the software can follow. [Lesson 11.4: Read configuration as an executable division of work](04-configuration-and-dependencies.md).
