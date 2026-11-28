# Lesson 4.1: What would count as evidence that the system is useful?

[Download the matching notebook](/downloads/04-01-concepts.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Next lesson](02-code-workshop.md)

## What you'll learn and why it matters

Distinguish a demonstration from a fair evaluation and state what would count as improvement. Harbour needs to know whether the service helps across the cases it intends to handle.

## Business context: Harbour

Imagine two polished replies shown in a demonstration, both for easy cases. They show what the system can do in those cases. An evaluation asks a question about performance and collects examples chosen to answer it. A benchmark is a defined set of tasks and scoring rules for comparison. Start with a case where a plausible answer would send work to the wrong team.

Define what a correct contribution means before treating model accuracy as service performance.

[Company and supply-chain context](../../HARBOUR.md) · [Module 4 business situation](../../reference/harbour-learning-journey.md#module-4)

## Start with two persuasive demonstrations

One assistant writes a polished response to Harbour's shortage complaint. Another generates a replacement program that runs a calculation much faster. Both demonstrations may be valuable. Neither yet establishes reliable operational performance.

An **evaluation** is an organised way to assess behaviour against stated criteria. It begins with the decision you need to make, not with whichever score a tool conveniently provides. Are you deciding whether to pilot an assistant, permit it to send messages or replace a calculation? Those decisions need different evidence.

## Examples, cases and benchmarks

A **test case** combines an input with an expected behaviour. For the shortage assistant, a case could supply contradictory delivery records and require it to preserve the disagreement. The expected behaviour need not be one exact sentence; it can be a set of required and prohibited claims.

Write the test in ordinary language first. Give the assistant a dispatch record for twelve and a customer report of ten. A passing result must keep both figures and their sources distinct and leave receipt unresolved. “The warehouse lost two boxes” fails, even if the answer is short and reads well. That test can grade many wordings without requiring one exact phrase.

A **benchmark** is a specified collection of tasks and scoring rules. Its value depends on whether the cases represent the intended use. A model ranking on unrelated puzzles cannot settle which system will handle your client's order exceptions.

An evaluation set should include normal work and consequential boundaries: missing evidence, contradictory sources, unusual names, insufficient permissions and questions outside scope. If you select only examples that already worked, you are examining successful demonstrations rather than estimating reliability.

## Correctness comes before speed

A code-generation task might translate Python into C++ or Rust. **Compilation** turns source code into an executable program for a target environment. A compiler can reject invalid syntax or types. It cannot generally tell whether the generated program preserves the original business meaning.

A valid program can still calculate the wrong result. A fast program can skip work. Before reporting a speedup, define what outputs must agree, what differences are acceptable and what happens for unusual inputs.

For an invoice amount, rounding rules and currency precision matter. For an approximate scientific calculation, a justified numerical tolerance may be appropriate. A tolerance is a permitted difference, not an excuse introduced after seeing the result.

## Language and algorithm are separate choices

An **algorithm** is a procedure for solving a problem. Imagine checking every pair of delivery records for duplicates. As the collection grows, the number of comparisons can grow much faster than the number of records. A different procedure using a lookup structure may require far fewer comparisons.

Translating the first procedure into a faster language can help. Changing the procedure can help more. If a model does both, attribute the gain carefully. The improvement is not necessarily a property of the target language alone.

Consider a small programming problem. The task is to find the consecutive section of a numerical sequence with the greatest sum. One algorithm tries many possible sections. Another maintains a running best. The mathematical task is the same; the amount of work differs.

## Measurement needs boundaries

**Latency** is elapsed time to a defined point. Does your measure include preparing input, generating code, compiling it, starting a process or only running the calculation? Those are different quantities. **Throughput** concerns how much work is completed over time. A system can have good throughput and still make an individual user wait.

Repeat measurements when timing varies. A median is the middle observed value after sorting; it is less influenced by one unusually slow run than the mean, which is the arithmetic average. Report the spread as well as a central value. Never select the fastest observation without explaining that selection.

A faster component may barely change the end-to-end process. If a calculation occupies 5% of total elapsed time and becomes ten times faster, the remaining 95% is unchanged. Under that simplified assumption, total time falls to 95.5% of its previous value. The organisation gains about 4.5%, not tenfold improvement.

## Reliability includes failure behaviour

A system that refuses an unsupported request appropriately may be better than one that always produces an answer. Count invalid outputs and failures separately. Otherwise, excluding them can make a weak system look accurate on the subset it happened to complete.

Similarly, include human review and correction. A technically cheap model that requires repeated specialist repair may produce a more expensive workflow. “Cost per model call” and “cost per correct completed case” answer different questions.

## A fair comparison

Freeze a set of cases, define criteria before running, keep a baseline, record configuration and inspect failures. A **baseline** is a simpler comparator, such as a rule, an existing process or a deterministic calculation. It tells you whether added complexity earns its place.

**Check:** A founder says, “Our AI reduced drafting time by 70%, so service productivity rose by 70%.” Explain what remains unknown. Your response should identify review effort, the share of work spent drafting, delays elsewhere, quality and whether freed capacity actually changed an outcome.

## Continue the module

The [complete module route](README.md) continues into the technical mechanism, [source walkthrough](05-source-walkthrough.md) and [completed organisational design case](06-design-lab.md). Use those lessons to carry this introduction into a fuller implementation and business decision.

## Read the organisational connection

Usefulness requires a defined population, consequence and comparison. The research chapter explains [benefit evidence](../../reference/research/04-implementation.md#benefits-need-a-population-and-a-comparison).

## Practical activity: Define the evaluation unit and denominator before calculating accuracy.


### Predict and follow the values

What is this rule's accuracy on these four cases?

```python
truth = ["review","review","clear","clear"]
predictions = ["clear"] * 4
correct = sum(a == b for a, b in zip(truth, predictions))
print("Correct:", correct, "Cases:", len(truth), "Accuracy:", correct / len(truth))
```

Lay the four true labels beside the four guesses. The pairs are review/clear, review/clear, clear/clear and clear/clear. `zip` forms those pairs in order, and Python counts each successful equality test as one when adding. Two of four gives 0.5 accuracy. Circle the two mistakes and identify exactly whose cases an “always clear” rule would miss.

### Complete the exercise

**Worked answer.** 0.5. The score describes these cases and does not show that the population is representative.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Choose two easy cases and two troublesome cases for an evaluation. State one behaviour all four should meet and one business measure to observe separately.

Record your answer before checking the solution.

### Worked solution for the new case

Use routine quantity comparisons and difficult cases such as missing evidence or conflicting reports. Every draft should preserve source and uncertainty. Follow case resolution separately from draft quality.

## What to remember

A polished example shows one possibility. A benchmark supplies cases and scoring rules. An evaluation needs a stated comparison and a question the cases can answer.

## What this means for the business process

Choose a defined group of deliveries and a baseline before judging the assistant. Include disputes that are difficult to route, and measure unsupported claims and follow-up effort alongside speed.

For the research behind this design choice, read [Benefits need a population and a comparison](../../reference/research/04-implementation.md#benefits-need-a-population-and-a-comparison).

## Next lesson

The next workshop shows why equal accuracy can hide a difference that matters to the receiving team. [Lesson 4.2: Compare equal accuracy with unequal consequences](02-code-workshop.md).
