# Lesson 5.3: A knowledge assistant is also a design of authority

[Download the matching notebook](/downloads/05-03-business-and-organisation.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Previous lesson](02-code-workshop.md) · [Module route](README.md)

## What you'll learn and why it matters

Explain what policy, dispatch records and customer reports can each establish. The goal is to give the assistant an evidence role without letting search results settle disputed authority.

## Business context: Harbour

A policy says when credit is allowed, a warehouse note says what was dispatched, and a customer email says what arrived according to the customer. A search can bring up all three. Ask what question each source can answer and who can resolve a conflict. The position of a search result cannot grant the author of an email authority over credit policy.

Assign responsibility for correcting a policy source and notifying people whose work relied on it.

[Company and supply-chain context](../../HARBOUR.md) · [Module 5 business situation](../../reference/harbour-learning-journey.md#module-5)

## Three sources tell different stories

**Fictional case.** Harbour has an approved credit policy, a team procedure and an interview with an experienced account manager. In this policy-conflict vignette, “finance approves” means an authorised finance manager holds the remedy decision; other finance staff process authorised account changes. This is one possible placement of the manager role, not a change to the executable `manager` permission or a right held by all finance staff. The procedure asks operations to verify delivery first. The account manager says small cases are often resolved informally to preserve customer relationships.

A user asks, “Who approves a small disputed credit?” A single smooth answer could hide three different kinds of source: a formal rule, a prescribed sequence and an account of practice.

## Representations deserve different interpretations

The routines review separates written objects, people's understandings and what they do in particular situations. A policy is evidence of a formal rule. An interview can reveal one person's understanding and experience. It does not independently establish how all cases are handled. Repeated observations and event evidence may establish patterns while still missing off-system conversations.

The assistant should preserve source type rather than treating every sentence as an equivalent fact. A useful answer may say what the approved rule requires, what supporting procedure describes and what an interview suggests should be investigated.

The same distinction matters in research. A retrieved interview passage is evidence for analysis, not a completed theoretical explanation. A generated theme needs examination against counterexamples and the study's method.

## Finding language does not reconcile knowledge

Carlile, discussed in Research chapter 2, helps explain why sharing information can still leave disagreement. Common fields and vocabulary can help with a **syntactic** boundary, a difference in how information is represented. Explaining that “approval” means financial authorisation to one team and customer agreement to another addresses a **semantic** boundary, a difference in meaning. If teams disagree about acceptable risk or response time, they face a **pragmatic** boundary: different interests that may require negotiation.

An assistant can help expose those differences by showing passages side by side. It should not silently transform an unresolved policy dispute into a new policy. That would allocate decision authority through a text-generation step without an agreed mandate.

## The index and prompt influence which claims count

The decision-premise lens from Research chapter 3 applies before the final answer. Which documents are indexed? Which source types rank higher? Does the prompt treat official policy as binding, and how does it handle local exceptions? Who sets the current-version flag?

These are governance choices. A technical team can implement them, but the organisation must own them. A passage can resemble the question closely without being the right authority for an answer. The organisation needs rules about which sources take priority for this task.

A project team can make this practical by creating a source registry during its initial investigation. Record source owner, scope, version rules, status, update mechanism and how users challenge an answer. This also exposes whether the client has a knowledge-governance problem that must be addressed alongside retrieval.

## Design for disagreement and correction

For policy questions, distinguish current authoritative instructions, contextual accounts and unresolved conflicts. For research exploration, permit multiple interpretations and make their origins visible. The same corpus can support different tasks only if the response rules make that distinction clear.

A correction route needs an owner and an expected action. A “thumbs down” is useful feedback only if someone can diagnose whether the problem is a source, access rule, retrieval result or answer. Repeated corrections may reveal a flawed category rather than isolated generation errors.

## Retrieval creates possibilities differently for different actors

The search workshop filters records before returning them. That materially changes what the answer can draw on. It is evidence of a technical boundary, not proof that every authorised user can understand or resolve what they retrieve.

For a policy owner with source access and revision authority, a conflict display may enable correcting inconsistent instructions. For a frontline user, it may enable recognising uncertainty and escalating, while leaving resolution outside their authority. Research chapter 6 calls these **candidate affordances**: proposed possibilities for particular people to act through the system. They remain candidates until the necessary conditions and use are investigated.

A filter can support confidentiality while limiting the evidence available for a case. Keep that trade-off visible. A prompt asking for certainty cannot repair an intentionally unavailable source or confer authority to adjudicate a dispute.

Specify what each user can do after finding conflicting passages. Then trace whether that action occurs and reaches an owner who can respond. This investigates actualisation instead of equating retrieval success with knowledge governance. The transfer is based on [Research chapter 6](../../reference/research/06-technology-in-practice.md).

## Apply the idea

Draft an answer using the three fictional sources. What additional evidence would you need before recommending a change to the process?

**Worked answer:** “The approved policy in this vignette gives an authorised finance manager the credit decision, and the procedure calls for delivery verification by operations first. One account-manager interview describes informal handling of some small cases; this is a reason to investigate practice and authorised exceptions, not evidence that the formal policy has changed.”

The answer is longer than “finance approves”, but its distinctions are useful. If the task is a frontline instruction, the assistant should foreground the current approved rule. If the task is a research memo, the tension itself is analytically important.

**Rival explanation:** Informal resolution may be an accepted exception, a workaround, a reporting misunderstanding or unauthorised action. One interview does not settle which. Identify who to speak with and what cases to examine.

**Try it:** Map which sources have authority for which claims. Then describe two answers, one for operational guidance and one for research analysis. Explain why they should differ.

**Research basis:** [Research chapter 2](../../reference/research/02-coordination.md), [Research chapter 3](../../reference/research/03-decisions.md) and [Research chapter 5](../../reference/research/05-routines.md). The linked chapters explain these perspectives; the fictional case illustrates their application.

## Continue the module

The [complete module route](README.md) continues into the technical mechanism, [source walkthrough](05-source-walkthrough.md) and [completed organisational design case](06-design-lab.md). Use those lessons to carry this introduction into a fuller implementation and business decision.

## Read the organisational connection

Access to a policy passage does not confer authority to settle a disputed interpretation. The research chapter explains [permission and authority](../../reference/research/03-decisions.md#permission-and-authority).

## Practical activity: Expose a policy disagreement instead of choosing silently.


### Predict and follow the values

Does this declared-value conflict require an accountable resolution?

```python
rules = [{"id":"A","key":"remedy_owner","value":"manager"},{"id":"B","key":"remedy_owner","value":"regional lead"}]
values = {rule["value"] for rule in rules if rule["key"] == "remedy_owner"}
conflict = len(values) > 1
print("Conflicting declared values:", values)
assert conflict
```

Each rule names the same decision but assigns it to a different role. The braces around the selection build a set, keeping each distinct owner once. Two different owners make its length two. Try assigning both rules to the same role on paper. Would the set still reveal that two source documents had to be maintained?

### Complete the exercise

**Worked answer.** Yes. The example compares explicit rule values; it is not a universal detector of contradictions in prose.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Independent Harbour design record

Harbour’s investigator needs the policy relevant to the disputed delivery. An old rule or another region’s rule can sound convincing while being unsuitable. Finance also needs to know which policy governed an account correction. Finding text is therefore part of maintaining a dependable evidence and decision process.

**Task:** Design a policy source register showing owner, region, effective version, correction route and response to conflicting passages.

Before reading the worked direction, write a short response covering: the affected customer or receiving team; the evidence and work needed across functions; and one condition that would make the proposed arrangement unsuitable. State any additional fictional assumption rather than treating it as a supplied fact. Use the course workbook or a personal copy of this notebook.

### Worked direction for comparison

A source owner maintains approved policy; access checks establish scope; retrieval selects within that scope. The investigator can inspect source identity and refer a conflict. Finance’s need for a valid correction basis cannot be satisfied by a high similarity score alone.

Other arrangements can be defensible. Check that the proposal names who accepts the work, preserves unavailable evidence and distinguishes technical execution from a business outcome.

## Read the policy’s role precisely

In the written policy-conflict vignette, “finance approves” refers to an authorised finance manager. Other finance staff process an authorised adjustment. This leaves the manager permission and the distinction between source authority and informal practice intact.

## Research extension: examine the wider arrangement

[Infrastructure and standards](../../reference/research/07-infrastructure-and-standards.md#standards-make-comparison-possible-and-require-continuing-work). Retrieving two quantity records does not make their units comparable. Follow the worked example and identify who maintains the shared meanings.

## Apply it to a new case

Two current documents give incompatible instructions for the same remedy. Design what a brief should show and who should resolve the conflict.

Record your answer before checking the solution.

### Worked solution for the new case

Show both claims with source and version and mark their application unresolved. Refer the conflict to the policy owner, while the case owner keeps the investigation open.

## What to remember

A policy governs a remedy, a dispatch record describes a system entry, and a customer report describes the customer's account. Finding them together does not reconcile their claims.

## What this means for the business process

Assign an owner to each kind of evidence and name who resolves disagreements. Show conflicting claims with their sources so the receiving investigator can ask the right people rather than accepting the highest-ranked answer.

For the research behind this design choice, read [Shared data and shared meaning](../../reference/research/02-coordination.md#shared-data-and-shared-meaning).

## Next lesson

Next look at how document boundaries and numerical ranking change which pieces of evidence are visible in the first place. [Lesson 5.4: Calculate similarity and inspect what ranking means](04-vectors-and-ranking.md).
