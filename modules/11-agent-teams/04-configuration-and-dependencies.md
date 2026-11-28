# Lesson 11.4: Read configuration as an executable division of work

[Download the matching notebook](/downloads/11-04-configuration-and-dependencies.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Next: follow a real crew](05-source-walkthrough.md)

## What you'll learn and why it matters

Read settings as instructions about which tasks run and what their results supply to later work. This makes changes to the division of work reviewable.

## Business context: Harbour

A configuration is a set of settings that tells software what to run and how. A task listed below another one is not necessarily dependent on it; the dependency exists when it requires the earlier result. Read the settings as instructions for an actual case and identify where the result passes from one task to the next.

Diagnose a task cycle or dependency that prevents an apparently parallel plan from completing.

[Company and supply-chain context](../../HARBOUR.md) · [Module 11 business situation](../../reference/harbour-learning-journey.md#module-11)

## Configuration changes behaviour

Look at the two jobs in the example below. Which one needs an earlier result before it can begin? Read the name under `context` to find the prerequisite, and the name beside `agent` to find the assigned contributor. These settings are written in **YAML**, a text format in which indentation shows which entries belong together. When you see `>`, the indented lines beneath it form one text value. A program reads these settings to construct the tasks it will run.

In a configuration-based implementation, agent settings can describe a role, goal and background. Task configuration describes work, expected output and assigned agent. An `expected_output` description tells a model what is wanted. It does not independently test whether the output exists or is correct.

## A dependency is more than an ordering preference

```yaml
collect:
  description: Collect the supplied delivery evidence without adding facts.
  expected_output: A record containing source IDs and unresolved differences.
  agent: researcher

assess:
  description: Assess the evidence against the supplied policy.
  expected_output: A supported finding with missing information identified.
  agent: analyst
  context:
    - collect
```

This is an illustrative task configuration, not a standalone application. A loader or framework still has to create agents and task objects, resolve names and execute a process. The dependency says the assessment needs collection output. It does not necessarily provide the original evidence in full: inspect what the predecessor actually returns.

If `collect` compresses away “customer reports”, the analyst may receive a stronger claim than the source supports. A reviewer consuming the same compressed result can repeat the error. Additional agents do not create independent evidence automatically.

## Sequential and hierarchical are process choices

A sequential process executes the declared task route. A hierarchical process gives a manager role machinery to allocate and review work. The latter can adapt to a varying task but introduces another model-mediated coordination layer. It still needs explicit tools, evidence, stopping rules and result checking.

Neither process is inherently an organisation design. A software manager choosing a task does not establish authority over finance staff. A sequential task pipeline can support a highly collaborative human process. Analyse technical scheduling and organisational allocation separately, then connect them deliberately.

## Make hidden inputs visible

Task strings can contain placeholders such as `{requirements}`. Values supplied at kickoff become part of the task. A prompt can therefore change even when its YAML file is unchanged. Record the template revision and substituted values in an experiment.

Likewise, a source project's tool list determines whether an agent can read, write or execute files. A role description saying “researcher” does not reveal those powers. Inspect tool registration and execution paths alongside the configuration.

**Worked check:** The YAML names a `test_task` and asks for a test summary. What establishes that testing occurred? Inspect executed tools, test artefacts, outcomes and scope. A generated summary alone establishes that text was produced. It does not establish backend correctness or frontend behaviour.

## Read the organisational connection

Configuration encodes categories, permitted contributions and criteria before execution starts. The research chapter explains [decision premises](../../reference/research/03-decisions.md#decision-premises).

## Practical activity: Find ready work from completed prerequisites.


### Predict and follow the values

Which task is ready after records alone is complete?

```python
tasks={"records":[],"policy":[],"compare":["records","policy"]}
done={"records"}
ready=[name for name,dependencies in tasks.items() if name not in done and set(dependencies)<=done]
print("Ready:",ready)
assert ready == ["policy"]
```

Try the dependency test for “compare” with only records in `done`. The symbol `<=` between sets asks whether every prerequisite is already present. Policy is missing, so compare must wait. Add policy to the completed set in a copy and run the selection again. Explain why the code also excludes a task that has already finished.

### Complete the exercise

**Worked answer.** policy is ready. compare still needs its other prerequisite.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

### Programming practice

Write ready(tasks, done) to find uncompleted tasks whose dependencies are complete.

Start with the placeholder in the notebook, then compare with this worked solution. The contrasting checks are part of understanding the contract.

```python
def ready(tasks, done):
    return sorted(name for name,deps in tasks.items() if name not in done and set(deps)<=set(done))

assert ready({"a":[],"b":["a"]},[]) == ["a"]
assert ready({"a":[],"b":["a"]},["a"]) == ["b"]
```

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Remove one required source from the task settings. State what changes for the investigator and which test should catch it.

Record your answer before checking the solution.

### Worked solution for the new case

The draft can now proceed without that contribution. A negative test should require missing or conflicting evidence to remain visible rather than be treated as a complete brief.

## What to remember

A setting can change which input reaches a task. Listing a task earlier differs from declaring its result as a prerequisite. Configuration changes can therefore change behaviour.

## What this means for the business process

Review task settings with the people who own the process. A change that makes a source optional can change what the adviser is offered and should be evaluated as a change in the basis of the decision.

For the research behind this design choice, read [Decision premises](../../reference/research/03-decisions.md#decision-premises).

## Next lesson

The next workshop tests missing and circular prerequisites, then checks whether independent calls actually overlap. [Lesson 11.5: Find missing prerequisites and task cycles](05-source-walkthrough.md).
