# Lesson 7.2: Train and reconstruct a low-rank update

[Download the matching notebook](/downloads/07-02-code-workshop.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Train and reconstruct the small low-rank update. Learn what a successful reload can establish before relying on the resulting model in Harbour's workflow.

## Business context: Harbour

Imagine a large table of numbers that turns an input into an output. An adapter can add a change calculated from two smaller tables. Low rank restricts the form of the change so fewer values need to be fitted. In the lab, follow how the two tables combine and compare the output from using them separately with the output after combining their change into the original transformation.

Inspect a low-rank update and distinguish trainable parameters from the fixed base model.

[Company and supply-chain context](../../HARBOUR.md) · [Module 7 business situation](../../reference/harbour-learning-journey.md#module-7)

Treat the two learned tables as parts of one change. The reconstruction comparison checks the output before and after reloading. It tests reproducibility on the supplied input.

## Practical activity: Train and reconstruct the transparent linear update.


### Predict and follow the values

Does reload equality test reconstruction or business usefulness?

```python
from ai_orgdesign.labs.m07 import demo
result = demo()
print(result)
assert result["base_unchanged"] and result["reload_equal"]
assert result["loss_after"] < result["loss_before"]
```

Trace the three claims returned by `demo()`. The helper begins with a fixed base matrix, adjusts two smaller matrices on example pairs, saves its state, then loads it back. A smaller loss shows a closer fit to the training task. Matching outputs after reload check persistence. A separate equality check asks whether the original base moved. Each claim can fail independently.

### Complete the exercise

**Worked answer.** It tests reconstruction of the saved model state. Business usefulness needs an appropriate task comparison.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

List what you must save to recreate the same low-rank output, and state a separate task test.

Record your answer before checking the solution.

### Worked solution for the new case

Retain both learned tables and the base transformation they change. Compare reconstructed outputs on the same inputs, then evaluate the actual routing or drafting task on held-out examples.

## What to remember

Two smaller sets of numbers represent a restricted change to the original transformation. Reconstructing the same output checks that the saved change can be used again.

## What this means for the business process

Require a repeatable reconstruction check before handing a trained component to the team that will operate it. Evaluate the work outcome separately with relevant cases and the current baseline.

For the research behind this design choice, read [An evidence path without skipped steps](../../reference/research/06-technology-in-practice.md#an-evidence-path-without-skipped-steps).

## Next lesson

Next examine who can question the categories that an adaptation has learned, even when its saved state is sound. [Lesson 7.3: A specialised model still needs people to question its categories](03-business-and-organisation.md).
