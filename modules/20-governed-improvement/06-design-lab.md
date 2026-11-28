# Lesson 20.6: Complete a defensible service decision

[Download the matching notebook](/downloads/20-06-design-lab.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Research chapter](../../reference/research/05-routines.md)

## What you'll learn and why it matters

Use the capstone to defend a decision about Harbour's service. Explain what the integrated run shows, how people would operate it and which outcomes still need evidence.

## Business context: Harbour

The final decision brings together three questions: did the program perform the agreed task, can Harbour operate it when things go wrong, and does it help the customer get a better resolution? Use a difficult case to test each claim. Record what the available evidence supports and what still needs checking before a wider release.

Defend the end-to-end Harbour design, including supply-chain dependencies, finance boundaries, failure handling and evidence still needed.

[Company and supply-chain context](../../HARBOUR.md) · [Module 20 business situation](../../reference/harbour-learning-journey.md#module-20)

Start with the local baseline before adding the model. Follow the decision receipt and case version across a retry, then inspect the candidate gate. The independent rehearsal repeats the access and recovery checks on a fresh database.

## Build a portfolio you can demonstrate

**Your client brief.** Harbour's customer operations lead has asked whether an assistant could prepare a delivery investigation for the right team. A customer reports missing boxes. The adviser can read the order, while confirmation of receipt may have to come from the warehouse or the customer. Finance needs to know when an invoice query belongs with them. The lead needs a recommendation about a limited pilot and an engineer who can reproduce the evidence behind it.

Choose one improvement you will own. For example, you might change how a report with no count is handled, improve retrieval for a damaged-box report, or add an acceptance check that catches a draft for the wrong case. Describe the failure in the existing version first. Record an input that exposes it and the expected behaviour. Make the smallest change that addresses it, then rerun that input and the other cases to see what else changed. Preserve a failure or limitation alongside any improvement.

| Deliverable | What another person should be able to do with it |
| --- | --- |
| One-page client brief | Identify who has the problem, follow a case across the customer, operations and finance, and find the decision that requires a named human owner. |
| Reproducible implementation | Open your saved notebook or code, follow your setup and run command, locate your change, and repeat a check with fictional records. State whether you used a rule, a scripted model substitute or a live model at each stage. |
| Evaluation record | Inspect predictions from a simple baseline and your candidate on the same cases. Keep the case IDs, expected and observed results, failures and number tested. Explain one disagreement in business terms. Record any observed live usage separately. |
| Release and recovery note | Find the permitted pilot scope, an exclusion, the receiving team's review capacity, the manual fallback and a condition for pausing. Follow a lost decision response through recovery using your test results from the independent deployment exercise. |

**Five-minute demonstration.** Start with the adviser's question about H-17. Show one record travelling through your own change, one case that challenges it, and the resulting review or referral. Ask a colleague to reproduce one check using only your instructions. End by answering the operations lead's question. Would you run a limited pilot, under what conditions, and what evidence about customers or staff would change your mind?

For the reading route, trace the same examples on paper and submit the client brief and release decision with your assumptions labelled. For the implementation route, keep the code and evaluation record as well. Save your own copy of the notebook with your change, a short README with the reproduction steps, and the exported fictional results together. Anyone assessing your portfolio should be able to tell which work is yours, what ran locally and what remains a proposal.

The notebook includes a rule-based baseline and a text classifier that learns from five labelled development reports. Change one element of the candidate yourself, explain the change, and evaluate all three on the same four confirmation reports. Look at the mistakes individually. With four cases, changing one prediction moves the score by 25 percentage points. You can also compare the optional live drafts, which record the evidence supplied and the actual model usage.

## Prepare the decision record

The fictional Harbour case is an opportunity to connect an executable pattern with the organisation around it. The technical walkthrough supplies the mechanism. This exercise asks what contribution should be accepted, by whom and under which conditions.

Write a one-page decision record with a stated population and exclusions, the proposed contribution, authoritative sources, the people or services involved, acceptance conditions, refusal conditions, recovery and a comparison against an alternative. Keep unsupported assumptions visible. Do not fill a missing business rule by quietly turning a convenient software default into policy.

## Work the difficult case first

Suppose an improver repeatedly tests candidates against the same held-out cases. Explain why those cases eventually stop functioning as an independent test, even if their filenames never change.

Before running a variation, predict the result and its business implication. An exception is not necessarily a defect: denying a forbidden read or rejecting a stale approval can be the intended behaviour. Explain which distinction matters in this case.

**Worked reasoning.** Selection decisions convey information about the test set. Repeated optimisation against its scores can overfit the selection process without directly displaying labels. Keep separate development and final confirmation sets, restrict evaluation access, record the number of selection rounds and use a new representative comparison when scope changes. Human approval should examine the experiment design as well as the displayed score.

## Separate the technical claim from the service claim

The illustrative candidate is blocked without approval and passes the stated gate with approval. A candidate with more unsafe decisions is blocked even if its accuracy improves. Different dataset identities raise an error because the comparison is not the declared experiment. Promotion does not establish statistical significance or guarantee future performance.

The code checks support that local claim under the supplied fictional inputs. A service-level claim needs a defined comparison population, an observation period, a reference process and evidence about the surrounding work. Record failed and referred cases as well as successful ones. Omitting them can change both the denominator and the apparent benefit.

## Worked choice among alternatives

A fixed, periodically reviewed configuration may be safer and cheaper than automatic proposal generation. An improver can suggest changes without holding promotion authority. Versioning and rollback preserve a recovery route, but cannot undo every external consequence already caused by a released version.

A defensible decision can retain the simpler alternative, narrow the contribution, request more evidence or authorise a bounded pilot. It need not select the most technically elaborate arrangement. The reason should connect observed difficulties with an intervention that can plausibly address them.

## Check the completed explanation

A strong response defines unfamiliar terms, names the relevant owner rather than a vague human-in-the-loop, explains what the code establishes and identifies at least one rival explanation for a favourable result. It should also state what new evidence could change the decision. The linked research chapter supplies the theoretical argument and scholarly references; the case here is an application, not a finding from that literature.

## An offline illustration before the measured capstone

The offline `run()` illustration is in `src/ai_orgdesign/capstone.py`. The practical extension below uses `run_live()` with actual generated drafts and calculated evaluation results. It retrieves permitted current policy, accepts a source-labelled contribution, opens the authenticated application, records a simulated return-for-evidence decision, retries the same command and applies the declared improvement gate. The contribution and manager action are scripted. The evaluation figures are illustrative. No model decides the remedy.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from ai_orgdesign.capstone import run

with TemporaryDirectory() as folder:
    result = run(Path(folder) / "capstone.db")
    assert result["decision"]["status"] == "returned"
    assert result["replay_equal"]
    print(result)
```

Read the boundary field in the result before interpreting it. The integrated local example checks that its supplied components connect under the stated conditions. It does not show a real employee accepting a handoff, a live model supporting a claim, a payment happening or a released configuration improving an organisation.

**Worked final proposal.** Harbour can use the service to prepare evidence-linked material while investigators retain unresolved facts and managers retain remedy authority. Record owners handle corrections; operations owns the case; the engineering owner handles execution defects. Test with a bounded population and compare manual preparation, a simpler record view and the assisted route. Include evidence completeness, review effort, unsupported conclusions, waiting, reopening and customer outcomes. Expansion depends on those observations, not the mere fact that this capstone ran.

**Extension.** Propose one change to the retrieval corpus or acceptance contract. State its expected benefit and a negative case it could worsen. Run the relevant local checks, retain the baseline and describe a confirmation study. A defensible answer may choose not to release the change.

## Practical activity: Join actual model drafting, HTTP review, retries and measured evaluation.


The notebook is the easiest way to run this activity. The code cell beginning `from ai_orgdesign.workspace import project_root, live_mode` loads the course settings. `ROOT` records where the course files are, and `RUN_LIVE` records whether the optional provider call is enabled. The local steps can be read with live mode off. When running the snippets outside the notebook, use this setup once from a prepared checkout:

```python
from ai_orgdesign.workspace import project_root, live_mode
ROOT = project_root()
RUN_LIVE = live_mode()
if RUN_LIVE:
    from ai_orgdesign.provider import Gateway
    gateway = Gateway(max_requests=12, max_output_tokens=1000)
print("Live mode:", RUN_LIVE)
```

### Predict and follow the values

Does this capstone demonstrate cloud operation or real organisational benefit?

```python
print("The live capstone uses fictional evidence, a simulated reviewer and actual model responses.")
print("The reviewer returns the case for further evidence; no payment capability exists.")
```

Start with the fresh database file passed to `run`. Inside the helper, read the case, form one decision command, submit it twice, and compare the receipts. In the returned dictionary, `decision` describes the recorded action while `replay_equal` reports agreement between the replies. The candidate scores in this offline demonstration are supplied examples. For a portfolio decision, collect predictions and score them against labelled cases yourself.

### Use the live model

After [API setup](../../reference/live-model-guide.md), live mode sends an actual request with the exercise’s fictional data. With live mode off, this block reports that it skipped the request. When a result is returned, read its status and any facts separately from the wording.

```python
if RUN_LIVE:
    from tempfile import TemporaryDirectory
    from pathlib import Path
    from ai_orgdesign.capstone import run_live
    with TemporaryDirectory() as directory:
        result=run_live(gateway,Path(directory)/"capstone.db",action="return")
        print(result)
        assert result["replay_equal"]
        assert result["promotion"]["promote"] is False
else:
    print("Live exercise not run. Set COURSE_LIVE_MODE=1 in the local .env when ready.")
```

A failed or incomplete result must remain visible. The [live-model guide](../../reference/live-model-guide.md) explains authentication, quota, timeout, refusal and response-format problems, with the offline verification route kept separate.

### Complete the exercise

**Worked answer.** No. It verifies an integrated local learning path. The service proposal must identify the additional operating and outcome evidence needed.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Bring the whole business back into view

Use the [final Harbour organisation design review](../../WORKBOOK.md#final-harbour-organisation-design-review) to defend the service beyond its API outputs. Explain the customer need, goods and information flows, finance decision boundary, cross-functional dependencies, capacity, source correction and incident ownership. Compare the proposed arrangement with a simpler alternative and identify a condition under which it should be withdrawn.

A completed capstone run establishes selected local execution behaviour. It does not demonstrate a physical delivery, an account adjustment, customer benefit or adoption of the proposed responsibilities. Retain those distinctions in the final recommendation.

## Defend the proposal using the earlier operational records

Bring three separate teaching artefacts into the proposal: the SC-U1 compatible-quantity check from [Lesson 1.4](../01-standalone-foundations/04-evidence-pipeline.md#check-what-a-quantity-counts-before-subtracting), the SC-M1–SC-M4 comparison from [Lesson 4.4](../04-evaluation/04-measures-and-uncertainty.md#compare-drafting-effort-with-timely-investigation-resolution), and the receiving-team capacity calculation from [Lesson 17.3](../17-durable-volume/03-business-and-organisation.md#calculate-capacity-for-the-receiving-team). They are separate fictional exercises, not new observations or hidden inputs for the live H-17 capstone.

**Worked synthesis.** Refuse to calculate a discrepancy when units or item identity conflict. The constructed service comparison halves preparation effort from sixteen to eight minutes while timely investigation resolution stays at two of four cases. At thirty arrivals and twenty reviews per hour, the simplified review workload still exceeds capacity by ten cases. These observations support investigating evidence compatibility and receiving-team work alongside generation; they do not establish that more agents or more reviewers are necessarily the answer.

Connect that argument to the [remedy follow-through](../08-agents/03-business-and-organisation.md#follow-an-authorised-remedy-into-the-remaining-work). Describe what an accepted draft, a review decision, physical fulfilment and an account adjustment each establish. A candidate with a better model score may still be unsuitable if it creates unmanageable review work or a promise unsupported by stock and transport information.

## Apply it to a new case

An authenticated manager's connection drops after submitting a return-for-evidence decision. Design an end-to-end test for the retry, then explain what the case owner must still do.

Record your answer before checking the solution.

### Worked solution for the new case

Send the same command identity on retry, verify the same decision receipt and exactly one committed version advance, and reopen the saved case. The investigator must still obtain evidence and communicate a reliable next update.

## Independent deployment exercise

Harbour has a draft workflow, but a review response can be lost after the application saves the decision. The adviser may click again, or the server may restart before the adviser sees the result. The operations lead needs a service that can recover the decision and give the investigator a clear next step. Work through the exercise using fictional records and a fresh database.

### Reading route: lead the deployment decision

Ask someone to play the adviser or warehouse contact, or write out their answers as separate roles. Find out where the case waits, what proves that a decision was recorded and who handles the customer's next update. Sketch the work from report to resolution, including who accepts the handoff. Compare the proposed service with a simpler option in which advisers look up records and route cases manually.

Write a one-page release decision that a second reader can challenge. Include the pilot population, one case to exclude, the permitted contribution, who decides a remedy, what would block launch and who takes over when the service is unavailable. Explain why a successful retry protects a recorded decision yet cannot obtain the missing warehouse record. Use the [implementation comparison](../../reference/research/04-implementation.md#benefits-need-a-population-and-a-comparison) and the [worked process design](../../reference/research/09-process-architecture.md#worked-design-extend-the-boundary-of-success) to connect the evidence to your recommendation.

### Implementation route: build and exercise the service

Use the existing HTTP application factory and work through the following tasks before opening the reference implementation in the notebook. An application factory is a function that creates a service from settings such as its database location and the identities it accepts. Use an isolated database so every run begins with the same fictional case.

1. **Write acceptance checks before wiring the service.** Require an unauthenticated request to return 401, a signed-in north reviewer to read H-17, and a south reviewer to receive 404. Prepare and read a draft, checking that its sources and reported count survive. Use a scripted model substitute for reproducibility or run the separately marked live model activity and retain its result. Then send a return-for-evidence decision. Keep the exact command and its key, which identifies that decision attempt across retries.
2. **Exercise the incident and recovery.** Simulate losing the response after the server saved it. Recreate the service with the same database, send the same command and compare the receipts. A new command based on the old case version should receive 409. Read the case again and verify the version went up once and the audit record has one decision.
3. **Make an independent change.** Add a separate investigator identity. It should be able to read H-17 in its region and receive 403 when it tries to make a manager's decision. Run the full case path again. Explain how identity, case access and decision authority are checked at different points.
4. **Rehearse a local rollout.** Start the service in a second terminal using the launch instructions from [Lesson 19.5](../19-deployment-ownership/05-source-walkthrough.md). Follow its health and case-read steps. Record the exact command, observed outcomes and any manual fallback. If you stop and restart the server, compare the saved case rather than creating a second decision for the exercise.
5. **Hand it over and make a release decision.** Write a recovery note another person could follow. Name the owner who interprets the last recorded decision and the owner who resolves missing evidence. Keep a copy of the assertions, their results and the proposed conditions for continuing or stopping the pilot.

**Worked direction.** The draft gives the reviewer source-labelled evidence. The first decision returns the case for evidence and moves its version from one to two. Repeating the exact command after service recreation returns the stored receipt. A new command with an old version should fail without recording another decision. The investigator can read the case, while only the manager can decide it. The case owner still has to obtain the evidence and agree a reliable customer update. A release decision can approve another limited check or hold the pilot until the review and fallback are staffed. These outcomes are for the local rehearsal. A real rollout adds customer access arrangements, infrastructure, support and evidence from use.

**Review your work.** Ask another person to reproduce your checks or rerun them with a fresh database. Give them the scope and the observed results without explaining the answer first. The exercise is complete when they can distinguish a passed local check, the response to the simulated incident and the evidence still required for rollout.

## What to remember

The local exercise connects drafting, review, retry and evaluation. In the constructed comparison, preparation fell from sixteen to eight minutes while timely resolution stayed at two of four cases. Preparation and resolution therefore need separate measures.

## What this means for the business process

Before widening the service, agree who checks item identity and units, who resolves disputed evidence and who owns the remedy through fulfilment or account adjustment. Follow difficult cases from intake to resolution against the current process, and set a stop rule for unsupported conclusions or a growing review backlog.

For the research behind this design choice, read [Worked design: extend the boundary of success](../../reference/research/09-process-architecture.md#worked-design-extend-the-boundary-of-success).

## Put it to work

Use the workbook to document one process of your own. Map the current work and its dependencies, choose a bounded AI contribution, and state what evidence would support keeping, changing or stopping it. [Course workbook](../../WORKBOOK.md).
