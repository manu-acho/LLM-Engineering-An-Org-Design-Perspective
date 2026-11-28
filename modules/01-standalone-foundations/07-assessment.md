# Lesson 1.7: Exercises, failure cases and worked answers

[Download the lesson notebook](/downloads/07-assessment.ipynb) · [Notebook setup and study workflow](../../STUDY-WORKSPACE.md)

[Previous lesson](06-business-design.md) · [Module route](README.md) · [Workbook](../../WORKBOOK.md)

## What you'll learn and why it matters

Use the exercises to diagnose a change in model behaviour, a reply cut short and an unsupported claim. Each needs a different response when a service is in use.

## Business context: Harbour

Start by keeping two pieces of work apart: adding a sentence to the toy model's training set and changing a record in Harbour's case. The first can change which word comes next; the second can change what the brief is entitled to say. Write a prediction for each exercise before reading its answer. If it differs, check which input changed and whether the code counts examples, selects text or prepares evidence.

A complete first proposal must still work when a quantity is unknown or no recipient has accepted the case.

[Company and supply-chain context](../../HARBOUR.md) · [Module 1 business situation](../../reference/harbour-learning-journey.md#module-1)

## 1. Follow a learned change

**Exercise:** The original training set contains two `the → order` pairs, one `the → record` pair and one `the → evidence` pair. Add two sentences ending in `record`. Calculate the probabilities after `the` at temperature one.

**Worked answer:** there are six observations: order two, record three, evidence one. The probabilities are 2/6, 3/6 and 1/6. Greedy generation selects record. The change came from training data, not a new inference prompt or a verified business fact.

## 2. Explain a length-limited result

**Exercise:** Run `generate(train(TRAINING_TEXT), max_tokens=2)` in an interactive Python session after importing the lab. Explain its result.

```python
import foundations_lab as lab
result = lab.generate(lab.train(lab.TRAINING_TEXT), max_tokens=2)
print(result)
```

**Worked answer:** the result is `{'text': 'check the', 'stop_reason': 'length_limit'}`. The program reached its token bound before selecting `<END>`. Treating that result as complete would hide the stop condition.

## 3. Preserve uncertainty

**Exercise:** Replace the customer quantity with `None`. What should happen, and why is zero an unsuitable fallback?

**Worked answer:** `build_brief` raises `ValueError`. The input contract needs a known nonnegative whole quantity. Zero would assert that the customer reported receiving none, which the missing value does not establish. A future intake design could support explicit unknown quantities, but would need a separate representation and verification path.

## 4. Change a source without changing its meaning

**Exercise:** The shipment record becomes eleven while the customer report remains ten. Does the comparison in the current lab become one?

**Worked answer:** no. The comparison is defined as order quantity minus customer-reported quantity, so it remains two. The shipment fact becomes eleven and introduces a different discrepancy. A separate shipment-versus-report comparison could be added with its own basis. Quietly changing the calculation's operands would alter the contract.

## 5. Identify the unsupported claim

**Exercise:** A draft says, “The warehouse miscounted two boxes; issue a credit.” Identify the steps beyond the evidence.

**Worked answer:** it treats the reported discrepancy as a confirmed shortage, attributes a warehouse cause and proposes a business response without the required investigation or authority. A supported brief preserves the conflicting quantities and asks what evidence is needed next. Neither the tiny model nor the brief builder verifies the cause.

## 6. Recalculate the business case

**Exercise:** Keep 210 monthly uses, but assume preparation saves four minutes and review takes three. At £30 an hour and £180 monthly running cost, what is the scenario difference?

**Worked answer:** net effort reduction is one minute per use, or 210 minutes: 3.5 hours. Its capacity value is £105. Subtracting £180 gives minus £75 before implementation costs. This scenario does not show cash losses or savings by itself; it identifies assumptions under which the proposed capacity benefit would not cover that running-cost estimate.

## 7. Complete a design that can be challenged

**Exercise:** Prepare a short proposal containing the evidence, unresolved questions, technical contribution, recipient, correction route, action boundary and evaluation comparison. Include an alternative to using generation.

**Worked answer:** [the workbook's completed first design](../../WORKBOOK.md#a-completed-first-design) provides one defensible arrangement. Another can be justified if it preserves evidence, identifies accepted ownership and states the basis for its expected contribution. A proposal that merely names a human approver is incomplete without source access, capacity and a route to challenge premises.

## What the automated checks establish

Run `python3 -m unittest -v test_foundations.py` beside the lab file. The checks examine learned frequencies, changed training data, unknown contexts, stopping conditions, temperature, numerical stability, evidence status, validation, input preservation and execution from another working directory.

They do not establish model truthfulness, a secure external integration or business improvement. The distinction between a configured operation and an organisational consequence is developed in [the research evidence path](../../reference/research/06-technology-in-practice.md#an-evidence-path-without-skipped-steps).

The pilot is complete when the learner can explain the outputs and the design, including what each cannot establish. The next standalone modules are identified as planned in [the curriculum](../../CURRICULUM.md).

## Apply it to a new case

Construct a short exercise in which the model ends normally but the case is still open. Explain what the two outcomes mean.

Record your answer before checking the solution.

### Worked solution for the new case

The toy model reaches its end marker after writing its phrase. In a separate brief, the reported count and dispatch count still disagree. The first outcome marks completion of generation. The other requires a named investigator to obtain and reconcile evidence.

### Follow the values in the notebook

A test suite is a collection of small claims the program should satisfy. The loader gathers them from `test_foundations` and the runner executes them. Look at the run count and any named failure before reading the final status. The next cell changes a customer count to 13. Trace that case separately. A negative order-minus-report difference has an intelligible meaning even when every automated check passes.

## What to remember

A change in examples can change word choice. A length limit can end generation early. A difference between records can remain unresolved after both steps run successfully.

## What this means for the business process

Give Harbour's reviewer separate routes for an incomplete reply, a missing source and a disputed business claim. Each signals a different intervention. Keep each technical result at the level of evidence it can support when judging the service.

For the research behind this design choice, read [An evidence path without skipped steps](../../reference/research/06-technology-in-practice.md#an-evidence-path-without-skipped-steps).

## Next lesson

Module 2 carries the same evidence distinctions into a conversation, where an adviser can ask a follow-up that leaves the case number unstated. [Lesson 2.1: How a conversation becomes a controlled interaction](../02-conversation/01-concepts.md).
