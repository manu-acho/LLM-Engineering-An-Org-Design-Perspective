# Lesson 6.4: Calculate a training update and a task error

[Download the matching notebook](/downloads/06-04-learning-an-update.ipynb) · [Notebook setup](../../STUDY-WORKSPACE.md)

[Module route](README.md) · [Next: follow the data and baseline code](05-source-walkthrough.md)

## What you'll learn and why it matters

Follow one training update and distinguish improvement on a training case from performance on new work. This helps Harbour choose a measure that reflects the routing task.

## Business context: Harbour

Think of a rule that initially gives the word “invoice” little influence on a routing decision. If it makes a mistake on an example with that word, a training update can change a numerical value so the word has more influence next time. Follow one update before comparing errors. Improving an example used for training does not show the same improvement on new cases.

A numerical optimisation example explains fitting. Its loss is not a measure of customer resolution.

[Company and supply-chain context](../../HARBOUR.md) · [Module 6 business situation](../../reference/harbour-learning-journey.md#module-6)

## Fit a rule instead of specifying it completely

Consider a deliberately tiny numerical task: predict `y` from `x` using `prediction = weight × x`. The training examples are `(1, 2)` and `(2, 4)`. Start with weight zero. Predictions are zero and zero, so squared errors are four and sixteen. Mean squared error is ten.

Would increasing the weight help? Try one instead of zero. The two predictions change from 0 and 0 to 1 and 2. The target values are 2 and 4, so the new squared errors are 1 and 4. Their average is 2.5, down from 10. We can see on paper that moving in this direction helped.

The training loop needs a way to choose a direction and step size each time. The **gradient** gives the local slope of the error as the weight changes. For this particular average squared error, each example contributes `2 × input × (prediction − target)` to the slope. At weight zero the contributions are `2 × 1 × (0 − 2) = −4` and `2 × 2 × (0 − 4) = −16`. Their average is −10. The loop subtracts a fraction of that slope. With the chosen fraction of 0.1, the new weight is `0 − 0.1 × (−10) = 1`, exactly the change we just tried.

```python
examples = [(1.0, 2.0), (2.0, 4.0)]
weight = 0.0
learning_rate = 0.1
history = []
for step in range(4):
    loss = sum((weight*x-y)**2 for x, y in examples) / len(examples)
    gradient = sum(2*x*(weight*x-y) for x, y in examples) / len(examples)
    history.append((weight, loss))
    weight -= learning_rate * gradient
assert history[0] == (0.0, 10.0)
assert history[1] == (1.0, 2.5)
assert abs(weight - 1.875) < 1e-12
```

This is **gradient descent** in a one-parameter model. The training procedure changes the mapping using examples. The code's derivative was calculated for this particular loss; general neural libraries calculate derivatives through a computational graph using automatic differentiation.

## Why settings change learning

A much larger learning rate can overshoot. A small one can improve slowly. Repeating the data gives more update opportunities but does not establish generalisation. This tiny linear task is well behaved; real model loss surfaces and datasets are more complex.

A batch supplies several examples for an update. Gradient accumulation combines contributions across smaller batches before updating, often to manage memory. An epoch describes a pass through the data. These are separate controls. Doubling epochs does not mean doubling the model's useful knowledge.

## Measure the task the model will perform

For price regression, mean absolute error averages the absolute distance between predicted and actual prices. Root mean squared error takes the square root of mean squared error and penalises large errors more strongly. Both are in the target's units after the relevant transformation; MSE itself is in squared units.

For categorical routing, a £10 error has no direct meaning. Use category-level errors, precision and recall, abstentions and the consequences of misrouting. If finance is rare, a majority classifier can have high accuracy while missing finance entirely.

## Separate preprocessing from prediction

A word-vector vocabulary fitted on training descriptions maps words to columns. The predictor learns relationships involving those columns. At evaluation, use the same mapping. Rebuilding the vocabulary from test cases can leak information or change column meaning. Save the preprocessing with the fitted model.

**Worked check:** A training loss falls while held-out routing gets worse. That is a reason to examine overfitting, split design, label quality and distribution differences. It is not a reason to report the training curve as operational accuracy. The loss is the objective used for updating; the business decision needs evidence on cases it will actually encounter.

## Read the organisational connection

The selected error measure defines which differences the training procedure treats as costly. The research chapter explains [decision premises](../../reference/research/03-decisions.md#decision-premises).

## Practical activity: Calculate an actual gradient-descent trace from the written lesson.

A gradient describes how the loss changes locally with a parameter. A learning rate scales the update. Here the derivative formula is supplied for squared error; the example works through its arithmetic before relying on automatic differentiation.

`**` raises a number to a power in arithmetic. In a function call or dictionary expression the same characters can unpack named values; their meaning depends on the surrounding syntax.

### Predict and follow the values

What is the weight after the first update?

```python
examples = [(1.0,2.0),(2.0,4.0)]
weight = 0.0
history = []
for step in range(4):
    loss = sum((weight*x-y)**2 for x,y in examples) / len(examples)
    gradient = sum(2*x*(weight*x-y) for x,y in examples) / len(examples)
    history.append({"step":step,"weight":weight,"loss":loss,"gradient":gradient})
    weight -= 0.1 * gradient
print(history)
assert history[0]["gradient"] == -10.0
assert weight == 1.875
```

Work through the first update before running the loop. With weight zero, the predictions for inputs 1 and 2 are both zero. Against targets 2 and 4 the squared errors are 4 and 16, averaging 10. The gradient is −10. Subtracting 0.1 times that gradient moves the weight to 1. Now predict both outputs again. This is what one learning step changed.

### Complete the exercise

**Worked answer.** One. The initial gradient is minus ten, and subtracting 0.1 times that gradient increases the weight from zero to one.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

### Programming practice

Write update(weight, gradient, rate) for one gradient-descent step.

Start with the placeholder in the notebook, then compare with this worked solution. The contrasting checks are part of understanding the contract.

```python
def update(weight, gradient, rate):
    return weight - rate * gradient

assert update(0.,-10.,.1) == 1.
assert update(2.,0.,.1) == 2.
```

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Describe what happens if a feature weight increases while that feature is present, then name an evaluation case that could expose an unwanted effect.

Record your answer before checking the solution.

### Worked solution for the new case

The feature pushes its associated score further in the direction of the increase. Test an unrelated message containing the same word to see whether the rule overreacts.

## What to remember

An update changes the influence of a feature. Settings affect how learning proceeds. A lower training error does not establish a better route for future cases.

## What this means for the business process

Choose and document a task error with the routing owner, then check it on separate cases. Include mistakes that send work away from the only team able to act, even when those cases are uncommon.

For the research behind this design choice, read [Select controls for the work that can actually be assessed](../../reference/research/08-governance-and-accountability.md#select-controls-for-the-work-that-can-actually-be-assessed).

## Next lesson

The next workshop makes the fitted vocabulary visible and examines an ambiguous case the baseline must handle with that fixed vocabulary. [Lesson 6.5: Inspect fitted vocabulary and ambiguous predictions](05-source-walkthrough.md).
