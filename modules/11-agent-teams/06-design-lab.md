# Lesson 11.6: Divide work where specialisation earns its integration cost

[Download the matching notebook](/downloads/11-06-design-lab.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Next module](../12-stateful-agents/README.md)

## What you'll learn and why it matters

Decide where specialisation is worth an extra handoff. Compare complete designs for the same Harbour investigation.

## Business context: Harbour

A separate agent may help if one task needs different evidence or a different skill. It also creates another result to check and combine. Compare a single worker with the smaller independent parts of a divided workflow. Identify which division helps enough to pay for the extra handoffs in this case.

Choose a decomposition that preserves accountability and limits avoidable coordination.

[Company and supply-chain context](../../HARBOUR.md) · [Module 11 business situation](../../reference/harbour-learning-journey.md#module-11)

## Test whether four contributors are needed

**Fictional case.** Harbour proposes a researcher, policy analyst, drafter and reviewer agent for every enquiry. Some cases require a single status lookup; others require evidence interpretation and specialist judgement. Uniformly assigning four agents may add reports and delay without adding useful competence.

The team writes a contribution table. The researcher locates permitted evidence. The policy analyst applies current scope and identifies unresolved interpretation. The drafter prepares language. The reviewer tests specified claims against evidence. If the reviewer sees only the draft, it cannot independently check a source that the draft misrepresents.

## Use modularity as a contingent design choice

Modularity divides a system into parts with limited interactions. A clear interface can make components easier to replace. But tightly interdependent work can create repeated cross-boundary clarification. More modules can therefore increase integration work.

The [organisation design review](../../reference/research/01-organisation-design.md) distinguishes technical decomposition from organisational division. A software boundary is useful here when it creates a real difference in evidence, capability, checking or maintenance. Merely naming the same model four times does not establish those differences.

## Compare two complete arrangements

| Element | Four-stage crew | Bounded investigator plus independent check |
|---|---|---|
| Evidence collection | Separate researcher | Investigator uses permitted tools |
| Policy | Separate analysis task | Fixed required policy read with specialist escalation |
| Draft | Dedicated drafter | Investigator returns structured draft |
| Check | Reviewer consumes task context | Deterministic checks plus source-capable reviewer |
| Integration burden | Several task interfaces | Fewer interfaces, with explicit exceptional route |

Harbour pilots the second arrangement for routine cases and retains specialist collaboration for disputed interpretations. This is not a universal preference for fewer agents. It matches the selected population's dependency pattern.

## Calculate the review trade-off

Suppose four stages each add two minutes of service time, excluding waiting, while the smaller arrangement adds four minutes and a two-minute check. The potential difference is two minutes per case. If the four-stage route prevents more consequential errors, that extra effort may be justified. If all reviewers rely on the same incomplete summary, the extra time may buy little additional evidence.

Compare corrections against original sources, not agreement between generated opinions. Correlated errors can create apparent consensus. Independent checking requires a different evidential opportunity, not necessarily a different model brand.

## Fit the human work around the software contributions

The investigator's output goes to a case owner who can obtain missing evidence. The policy owner adjudicates recurring disputes. The reviewer can reject a claim without being penalised for slowing throughput. A process owner monitors whether the combination improves accepted work.

The configuration includes incentives and capacity. If every rejection creates a performance penalty for the reviewer, formal rejection rights may not translate into meaningful challenge. Shared goals and mutual respect across specialists affect coordination alongside schemas and task context.

## Learn from one revision cycle

After the first pilot week, reviewers repeatedly identify missing receipt conditions. Harbour changes evidence collection, not just the final wording. In the next week, source-complete cases improve while a new regional category remains problematic. That category goes to policy review rather than being patched into an agent's backstory.

**Worked decision:** Retain a separate specialist only when its contribution can be stated, evaluated and integrated. If removing an agent loses only another restatement, redesign the division. If it loses access to necessary expertise or an independent checking opportunity, preserve that contribution and improve its interface.

**Research basis:** [Coordination](../../reference/research/02-coordination.md) and [decision theory](../../reference/research/03-decisions.md) complement the division/integration argument.

## Read the organisational connection

Compare the benefit of specialisation with handoffs, reconciliation and maintenance. The research chapter explains [decomposition and integration](../../reference/research/01-organisation-design.md#when-more-agents-create-more-integration-work).

## Practical activity: Challenge a result using original facts rather than consensus.


### Predict and follow the values

Does the three-way agreement establish that reported receipt was twelve?

```python
source={"ordered":12,"reported":10}
claims=[12,12,12]
assert len(set(claims)) == 1
print("Generated agreement:",claims,"Source report:",source["reported"])
```

Converting the three generated claims to a set leaves one distinct value, 12. The source's reported field still holds 10. The assertion detects agreement among the generated claims. Which additional comparison would catch their shared error? Keep the order count and the reported count labelled when you make that comparison.

### Complete the exercise

**Worked answer.** No. Agreement can repeat a shared error. Check the original record.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Combine two specialist roles into one design and give a criterion for keeping them separate.

Record your answer before checking the solution.

### Worked solution for the new case

Keep them separate where they use genuinely distinct evidence or expertise and the receiving check is manageable. Compare total preparation and integration effort on the same work.

## What to remember

A separate contributor can bring expertise or evidence. Each extra boundary needs a result to be checked, combined and maintained.

## What this means for the business process

Keep the investigation together where knowledge and work are tightly linked. Separate a contribution where its boundary can be stated clearly and the receiving team can check it without duplicating the work.

For the research behind this design choice, read [When more agents create more integration work](../../reference/research/01-organisation-design.md#when-more-agents-create-more-integration-work).

## Next lesson

Module 12 follows a different dependency: work that must wait for an authorised decision and then continue later. [Lesson 12.1: State lets a workflow pause, recover and continue](../12-stateful-agents/01-concepts.md).
