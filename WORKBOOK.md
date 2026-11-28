# Workbook: evidence, mechanisms and the design of work

[Module route](modules/01-standalone-foundations/README.md)

## Start with the business

Read [Meet Harbour](HARBOUR.md) and keep three maps alongside the technical record: the movement of goods; the movement and interpretation of information; and the authorisation of commercial decisions. Mark the interfaces between customer service, warehouse, transport coordination, planning and finance.

The [Harbour learning journey](reference/harbour-learning-journey.md) supplies a business situation, design task and worked direction for every module. The business lessons and their notebooks include matching independent design activities. Label the current case background, a proposed responsibility and an observed exercise result separately.

## The cumulative output

The pilot ends with a short design for a delivery-investigation service. It should identify the problem, available evidence, unresolved claims, technical contribution, recipient, permitted next step and outcome measures. The quantities and business conditions are fictional.

1. After Lesson 1.1, draw the boundary between model and application.
2. After Lesson 1.2, identify a function's input, output and possible failure.
3. After Lesson 1.3, calculate the learned probabilities after `the`.
4. After Lesson 1.4, trace one source identifier through the prepared brief and request.
5. After Lesson 1.5, explain what the tiny model leaves out of a neural LLM.
6. After Lesson 1.6, compare lookup, drafting and specialist conversation.
7. After Lesson 1.7, test the design against an uncertain quantity and a missing owner.

The exercises and worked responses are in the lessons. A successful numerical answer is one part of the output. The design should also preserve the uncertainty and identify the work that remains for people and other services.

## A completed first design

**Problem:** operations needs a usable account of a reported delivery discrepancy. **Evidence:** the order records twelve boxes, the shipment record records twelve, and the customer reports ten. **Unresolved:** actual receipt and cause. **Technical contribution:** a source-labelled brief that preserves the disagreement. **Recipient:** an investigator who can obtain clarification and inspect the records. **Boundary:** the assistant cannot confirm a cause or issue a credit. **Correction route:** the investigator can revise a claim with its source, and the receiving team can return incomplete evidence. **Measures:** unsupported claims, preparation and checking effort, clarification and elapsed resolution time.

This is a proposed arrangement, not evidence that Harbour has implemented it or achieved a saving. The first comparison is structured intake with direct lookup versus the same intake with a draft. That comparison helps separate the contribution of generation from better evidence collection.

## Continue the record across the full course

| Modules | Add to the design record | Worked check |
|---|---|---|
| 2–3 | Conversation scope, action boundaries, inference and hosting choices | Explain a denied lookup and distinguish random from pretrained weights |
| 4–5 | Evaluation population, asymmetric errors, source registry and retrieval contract | Calculate the two equal-accuracy error costs and trace permitted policy P-2 |
| 6–7 | Label meaning, train/test boundary and adaptation artefacts | Identify an ambiguous routing label and reconstruct the saved low-rank model |
| 8–9 | Operating owner, current version, retry identity and loop budget | Explain why a repeated command differs from another proposed action |
| 10–11 | Contribution acceptance and task dependencies | Reject a wrong-case specialist result and repair a task cycle |
| 12–14 | Durable continuation, framework contract and capability boundary | Reject a stale approval, compare runtimes and follow the actual MCP exchange |
| 15–16 | Acceptance examples, baseline, trace and cost basis | Distinguish an observed runtime from an assumed token-price calculation |
| 17–18 | Review capacity, recovery, trusted context and policy lifecycle | Diagnose backlog and prevent an expired owner or obsolete policy from committing |
| 19–20 | Release conditions, support, evaluation, promotion and rollback | Defend the cumulative service slice and state which deployment claims remain untested |

Each module contains its worked reasoning and contrasting cases. The final [design lab](modules/20-governed-improvement/06-design-lab.md) combines the components and supplies a worked service proposal. A coherent final record should explain why the chosen arrangement fits the work, how actors can challenge unsuitable outputs and what evidence could justify expansion, revision or withdrawal.

## Practise forward-deployed engineering in Part 3

Forward-deployed engineering connects customer discovery, implementation, evaluation and rollout. The engineer learns how people do the work, builds a contribution with them, and checks what changes when it enters operations. The [OpenAI role description](https://openai.com/careers/forward-deployed-engineer-london-london-uk/) describes these responsibilities in a production setting.

**Reading route.** Act as the person who must explain the proposed deployment to Harbour. Use the cases and worked outcomes to ask what problem should be solved, who can accept the work, how to compare it with the current process and what would justify stopping. In the capstone, defend a release decision and an incident handover without assuming that a successful software check establishes a business benefit.

**Implementation route.** Keep a small evidence record from each module. Use it to build and test a local service path, simulate a lost decision response, check recovery after restart and rehearse serving requests from a separate process. The capstone asks for your own implementation and results before showing the reference, followed by an explanation of who would take over and what a customer rollout still requires.

| Module | Evidence to carry into the capstone |
| --- | --- |
| [15. Scope and acceptance](modules/15-problem-to-pilot/02-code-workshop.md) | Scope, comparison, exclusions and an input that the service must refuse |
| [16. Execution evidence](modules/16-harness-and-evidence/05-source-walkthrough.md) | A run record with instruction version, completion status and usage when observed |
| [17. Volume and recovery](modules/17-durable-volume/05-source-walkthrough.md) | A test of a failed or expired worker and a plan for the work waiting at review |
| [18. Context and access](modules/18-context-security/05-source-walkthrough.md) | A refused cross-boundary request and a rule for using current policy |
| [19. Deployment](modules/19-deployment-ownership/05-source-walkthrough.md) | Local start and stop instructions, observed responses and a fallback for advisers |
| [20. Improvement and capstone](modules/20-governed-improvement/06-design-lab.md#independent-deployment-exercise) | The reproducible checks, release decision and recovery note a colleague can use |

The exercise rehearses customer-facing engineering with fictional work and a local service. Supervised work with real users, integrations and production responsibilities provides a further test of those skills.

## Final Harbour organisation design review

The final record should allow a colleague unfamiliar with the notebooks to understand the company and assess the proposed arrangement. Address the following connected questions:

1. What customer need does Harbour meet, and how do purchasing, stock, fulfilment, transport and settlement contribute?
2. Where do goods, information and financial decisions follow different paths?
3. Which interdependencies require a standard handoff, shared evidence or direct discussion?
4. Who owns the unresolved case, individual source records, remedy approval and technical incidents?
5. What may the assistant read, prepare or propose? Which actions remain outside its authority and the implemented examples?
6. What time, access and discretion do recipients need to accept or challenge a contribution?
7. Which comparison and measures could establish a useful business contribution, including rework, waiting, review capacity and customer consequences?
8. How will the service pause, recover, correct affected cases and change or withdraw an unsuitable capability?

**Worked synthesis.** Harbour can propose a preparation service inside its delivery-investigation workflow while keeping warehouse, transport and finance expertise distinct. An operations case owner coordinates unresolved work; functional owners maintain their evidence; a manager reviews a proposed remedy; finance processes an authorised account change where required. These are proposed responsibilities whose practical acceptance must be tested. Technical support restores execution and helps identify affected cases; it cannot declare a disputed delivery resolved.

The supply-chain consequence of an error may be extra handling, replacement stock, customer disruption or disputed settlement. Those effects need appropriate evidence rather than an invented monetary conversion. Compare the assisted arrangement with improved intake and direct lookup. If the main problem is an unaccepted handoff, repair that arrangement rather than assuming a more capable model will solve it. State which parts of the proposal are implemented locally, which were simulated and which still need operational evidence.

## Carry forward a few concrete operational records

These small additions strengthen the existing design record rather than create a separate supply-chain assignment sequence. Record the worked values and then one reason why the result is not the whole business decision.

| Existing lesson | Artefact to retain | Worked comparison |
|---|---|---|
| 1.4 | SC-U1 identity/unit comparison | Compatible carton counts differ by two; a unit, item or line mismatch requires clarification rather than subtraction |
| 4.4 | SC-M1–SC-M4 population and service summary | Preparation falls from sixteen to eight minutes while timely resolution remains two of four; one case remains open overdue |
| 5.3 / 18.3 | Source and term ownership | Distinguish a policy owner, record owner and authorised decision role; an engineer maintaining the index does not inherit those rights |
| 8.3 / 12.6 | Remedy and awaited-work trace | Approval leaves stock feasibility, transport commitments and any applicable account treatment to be completed by their owners |
| 17.3 | Review workload/capacity assumptions | Thirty arrivals with one reviewer, sixty available minutes and three minutes per case implies capacity twenty and unserved incoming work ten per hour |
| 20.6 | Integrated recommendation | Use the preceding distinctions to defend scope, owners, evidence, measures and a simpler alternative |

These records can be kept in a personal notebook copy or written design document. No saved output file or previous kernel session is required by a later notebook. Distinct exercise identifiers are not merged into H-17, and a constructed comparison is not a measured claim about Harbour.

## Assemble your Harbour portfolio

Start with the [client brief and portfolio deliverables](modules/20-governed-improvement/06-design-lab.md#build-a-portfolio-you-can-demonstrate). Save your baseline and candidate results, an independent implementation change, and a release and recovery note. Use the five-minute demonstration to show what a colleague can reproduce.
