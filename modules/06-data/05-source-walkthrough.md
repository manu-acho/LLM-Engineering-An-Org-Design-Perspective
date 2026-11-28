# Lesson 6.5: Inspect fitted vocabulary and ambiguous predictions

[Download the matching notebook](/downloads/06-05-source-walkthrough.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Check that a word found only in test data stays outside the fitted vocabulary. Use an uncertain prediction to identify where Harbour needs an exception path.

## Business context: Harbour

Imagine a held-out message contains a word the training messages never used. A fitted vocabulary is the list of words the program learned to represent from its training examples. In the lab, check that the new word stays outside that list. Then compare the uncertain prediction with the original message instead of treating the selected queue as self-explanatory.

Inspect how preparation, fitting and evaluation stay separate in the classifier implementation.

[Company and supply-chain context](../../HARBOUR.md) · [Module 6 business situation](../../reference/harbour-learning-journey.md#module-6)

Fit the vocabulary once. Save a copy of its mapping and apply transform to a message with an unknown word. Compare the mapping before and after rather than assuming that seeing a new word trains the model.

## Practical activity: Keep a test-only word outside the fitted vocabulary.


### Predict and follow the values

Should transform add the test-only word to the learned vocabulary?

```python
from sklearn.feature_extraction.text import CountVectorizer
vectorizer = CountVectorizer().fit(["invoice tax", "delivery missing"])
before = dict(vectorizer.vocabulary_)
encoded = vectorizer.transform(["secretzzzz delivery"])
print(before, encoded.toarray())
assert "secretzzzz" not in vectorizer.vocabulary_
```

The call to `fit` learns the vocabulary from two short texts. The later call to `transform` uses those existing columns on a new message. “delivery” has a column and “secretzzzz” has none. Compare the column names before and after. Refitting on the new message would change the input representation the classifier expects.

### Complete the exercise

**Worked answer.** No. Transform applies the existing mapping. Fitting again would change the preprocessing experiment.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Run the fitted vocabulary check with a different unseen word, then decide what to do if the route is ambiguous.

Record your answer before checking the solution.

### Worked solution for the new case

Confirm the unseen word does not enter the mapping. Send an ambiguous route through the agreed review path and collect the case for later examination.

```python
new_word = "backorder"
assert new_word not in vectorizer.vocabulary_
vectorizer.transform(["delivery backorder"])
assert new_word not in vectorizer.vocabulary_
```

## What to remember

Transforming text applies the existing vocabulary. Refitting would change the comparison. A selected label may still hide ambiguity in the source message.

## What this means for the business process

Keep a route for cases the fitted categories handle poorly. Let the receiving team flag recurring exceptions and review whether they need new examples, a revised label or a different allocation rule.

For the research behind this design choice, read [Variation is a question, not a verdict](../../reference/research/05-routines.md#variation-is-a-question-not-a-verdict).

## Next lesson

Next define that allocation rule clearly enough for two people to label the same difficult request consistently. [Lesson 6.6: Redesign a routing task before learning its labels](06-design-lab.md).
