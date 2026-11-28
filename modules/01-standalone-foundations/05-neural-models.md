# Lesson 1.5: From the tiny model to a neural LLM

[Download the lesson notebook](/downloads/05-neural-models.ipynb) · [Notebook setup and study workflow](../../STUDY-WORKSPACE.md)

[Previous lesson](04-evidence-pipeline.md) · [Module route](README.md) · [Next: business design](06-business-design.md)

## What you'll learn and why it matters

Describe how a neural model uses learned numbers and context to score possible next pieces. Use that explanation to judge what a more capable model could change in Harbour's drafting step.

## Business context: Harbour

In the four-sentence model, “the” is always treated alike. In “check the delivery” and “check the invoice”, words elsewhere in the request can help predict what should come next. A neural language model processes text through layers of numerical operations, using values learned in training. First follow the scores it gives two possible next pieces, then see how a mistake during training can change the values that produced those scores. None of those scores verifies a shipment.

A larger neural model could write more fluent text without acquiring a missing delivery record. Inspect the mechanism before granting it more authority.

[Company and supply-chain context](../../HARBOUR.md) · [Module 1 business situation](../../reference/harbour-learning-journey.md#module-1)

In the Lesson 1.5 notebook, locate `scores = [1.0, 0.0, -1.0]`. Which position has the largest score? The lab converts them into probabilities. Compare the original and shifted scores to see which comparison stays constant. The example supplies these scores by hand before discussing how a real model produces them.

## What carries across?

The tiny model introduced representation, training, conditional probability, token selection and stopping. These ideas also help explain neural language models. The implementation differs substantially. A modern neural LLM does not normally keep only a table of adjacent word counts.

A **parameter** is a numerical value adjusted during learning. Neural models contain arrays of parameters used in numerical operations. A token identifier selects a learned numerical representation, often called an **embedding**. Its entries are not a list of human-written definitions. Training adjusts representations and other parameters to improve an objective across examples.

## Scores and probabilities

Return to the phone example. Suppose the possible next pieces are `delayed`, `ready` and `missing`. At one step a model might give them scores of 1, 0 and minus 1. The scores, often called **logits**, express a preference. They are not probabilities: minus 1 is not a negative chance, and 0 does not rule out `ready`.

**Softmax** turns those scores into a set of probabilities. It first turns each score into a positive number, then divides each by their total. That is like dividing each word's count by the total in Lesson 1.3, except the starting numbers now come from scores rather than from counted sentences. Mathematically these are positive for finite scores; floating-point computation can round extremely small values to zero. `exp(x)` means raising the constant e, approximately 2.718, to the power x. For scores 1, 0 and minus 1 at temperature one:

```text
exp(1) ≈ 2.718
exp(0) = 1
exp(-1) ≈ 0.368
total ≈ 4.086
probabilities ≈ 0.6652, 0.2447, 0.0900
```

The lab prints this calculation under `neural_score_illustration`. The scores are supplied by hand; no neural network produced them. The numerical operation is real, while the upstream neural computation is being explained conceptually.

To avoid overflow for large scores, the implementation subtracts the largest score before exponentiation. This shifts every score by the same amount and preserves the relative probabilities. It allows the check with scores 1000, 999 and 998 to run without trying to represent `exp(1000)`.

## Learning from prediction error

Suppose the training text says `the parcel is ready`. The exercise hides the final word, asks the model for its next-piece probabilities and then compares them with the observed word, `ready`. A common language-model training objective favours assigning a higher probability to that observed piece. The **loss** is a numerical measure used to evaluate the current prediction during learning. For a target with probability `p`, a negative-log-probability loss is `-log(p)`. A target assigned probability 0.5 has a loss of about 0.693; at 0.25, about 1.386. Lower loss under that objective means more probability was assigned to the target.

**Gradient-based optimisation** adjusts selected parameters using information about how the loss changes with them. This is different from the pilot's counting procedure. Later training modules will implement that process directly; this pilot does not claim to train a neural LLM.

Predictive loss is not business truth or organisational value. A training example can contain an inaccurate claim. A model can improve its predictive objective while preserving a misleading category. Evaluation must therefore connect the model's task to the intended use and evidence.

## Attention and context

The **transformer** architecture uses attention mechanisms to combine information from different sequence positions. In plain language, the computation forms context-sensitive representations rather than consulting only the preceding word. The original Transformer paper studied sequence-transduction tasks; it should not be described as a direct evaluation of today's instruction-following assistants. [Vaswani et al. (2017)](https://arxiv.org/abs/1706.03762)

Many text-generation LLMs generate autoregressively: they produce a token conditioned on available context, append it and continue. Modern systems vary in architecture and additional training. Instructions, conversation history and retrieved evidence must still be assembled by the application within the model's input and output limits.

The **context window** concerns the sequence capacity available for a computation under the model's rules. Longer context makes more material available; it does not guarantee that every qualification is used correctly. Missing evidence cannot be recovered from a claim that the interface remembers the case.

## Why fluent errors remain possible

A likely continuation is not an independently verified statement. A neural model may produce a familiar explanation for a delivery discrepancy without a source supporting that cause. Providing evidence can improve the available basis, but its use and the resulting claims still require assessment.

Sampling, greedy selection and temperature affect token choice. They cannot themselves check shipment truth. Additional training for instruction following or preferences can alter behaviour, but should not be described as a guarantee of factual correctness.

## Explain it back

Why is the word-count lab a legitimate learning example, and what would be misleading to claim about it?

**Worked response:** it actually estimates a small language model and performs inference, making probability and decoding inspectable. It would be misleading to claim that it has neural embeddings, attention, broad language competence, reliable reasoning about deliveries or the capabilities of a production LLM.

The [technology chapter](../../reference/research/06-technology-in-practice.md#an-evidence-path-without-skipped-steps) connects this discipline to organisational claims: demonstrate the operation that was tested, then identify the further evidence needed for a broader conclusion.

## Apply it to a new case

Change a three-token score example from `[1, 0, -1]` to `[1, 1, -1]`. Predict the relationship between the first two probabilities and explain its meaning to an adviser.

Record your answer before checking the solution.

### Worked solution for the new case

The first two scores now have equal probability under softmax. This is an equal preference between two possible text pieces in the example. It neither verifies an underlying claim nor gives the alternatives equal business authority.

```python
first, second, third = lab.softmax([1, 1, -1])
assert first == second and first > third
```

### Follow the values in the notebook

Treat the three scores as three competing next words. Softmax gives each score a positive weight and divides it by the total weight. The largest share should belong to the first word because its score is 1.0. In the temperature loop, follow that same first position in all three printed lists. A sharper preference changes the chance of selecting a word. How could you tell whether the underlying order record changed? You would have to inspect the record separately.

## What to remember

The toy count table makes the next-token calculation easy to see. Neural models learn numerical values and use context to produce scores. Converting scores to probabilities still measures choices of text.

## What this means for the business process

Compare model options on the same source-labelled cases. Test whether the draft preserves uncertainty, then separately observe whether advisers can use it. A stronger numerical prediction or a more fluent draft establishes only part of the path to a service outcome.

For the research behind this design choice, read [An evidence path without skipped steps](../../reference/research/06-technology-in-practice.md#an-evidence-path-without-skipped-steps).

## Next lesson

You can now explain what generation contributes. The next lesson asks who supplies the evidence, accepts the brief and follows up when a source is missing. [Lesson 1.6: Design the work around the contribution](06-business-design.md).
