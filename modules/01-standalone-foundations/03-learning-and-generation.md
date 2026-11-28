# Lesson 1.3: Train a tiny language model

[Download the lesson notebook](/downloads/03-learning-and-generation.ipynb) · [Notebook setup and study workflow](../../STUDY-WORKSPACE.md)

[Previous lesson](02-python-first-steps.md) · [Module route](README.md) · [Next: evidence preparation](04-evidence-pipeline.md)

## What you'll learn and why it matters

Train the tiny model on four sentences and predict its next word. The exercise shows how choosing examples can change model behaviour without changing any business records.

## Business context: Harbour

An adviser starts a note with “check the”. If a writing assistant could learn from four earlier notes, which word would it suggest next? This example follows one suggestion from the words in the notes to the tally the program stores.

Learning likely word sequences and investigating a delivery are different tasks. The small language model demonstrates learning, while the case still needs evidence.

[Company and supply-chain context](../../HARBOUR.md) · [Module 1 business situation](../../reference/harbour-learning-journey.md#module-1)

## A model small enough to inspect

These are the four notes the lab uses for training. Each line is one note.

```text
check the order
check the record
check the order
check the evidence
```

A **token** is one unit in a model's representation of text. The example tokenizer lowercases text and extracts words, numbers and selected punctuation. `Check the order` becomes the list `["check", "the", "order"]`. Modern model tokenizers often use word fragments or other units. This example's word boundaries are a deliberate simplification, not a rule about every LLM.

A **bigram model** predicts the next token using only the previous token. “Bi” refers to the pair. It is a statistical language model, but it has no neural network and no understanding of Harbour's delivery records. An **n-gram** is a group of a chosen number of neighbouring tokens: two for a bigram, three for a trigram. Counting pairs lets us see exactly what this model has learned. [Jurafsky and Martin, chapter 3](https://web.stanford.edu/~jurafsky/slp3/3.pdf)

## What training does

In “check the order”, which word comes immediately after “check”? It is “the”. Ask the same question about “the” and the answer is “order”. The program records each observation as a pair. For example, `(the, order)` records one occasion when “order” followed “the”.

The program can count the first and last words in the same way if we give them neighbours. Put a label called `<START>` before “check” and a label called `<END>` after “order”. The first row now tells us how this sentence starts, and the last row tells us where it ends.

| Where are we in the first sentence? | What comes next? |
| --- | --- |
| `<START>` | `check` |
| `check` | `the` |
| `the` | `order` |
| `order` | `<END>` |

Here are the four training sentences again, this time with a tally beside each one. Look down the **Word after “the”** column. Which word appears twice?

| Sentence the program reads | Word after “the” | Tally for “the” after this sentence |
| --- | --- | --- |
| 1. check the order | order | order: 1 |
| 2. check the record | record | order: 1, record: 1 |
| 3. check the order | order | order: 2, record: 1 |
| 4. check the evidence | evidence | order: 2, record: 1, evidence: 1 |

Compare rows 1 and 3. Both contain “check the order”. In row 1 the program records its first observation of “order” after “the”. In row 3 it sees that pair again and changes the count from one to two. Row 4 adds a new entry for “evidence”. Building these tallies from examples is what training does in this model.

### How Python finds the pair to count

Take row 1, “check the order”. Here are the two lists the loop uses for that sentence. In the second line, `[1:]` starts at position 1, which is the second item because Python counts positions from zero.

```python
sequence = ["<START>", "check", "the", "order", "<END>"]
# sequence[1:] is      ["check", "the", "order", "<END>"]
```

Pair the first item of each list and you get `("<START>", "check")`. Try the third item of each list: “the” from the original and “order” from the shorter list. The loop uses `zip` to produce one such pair at a time, stopping when the shorter list runs out.

```python
from collections import Counter, defaultdict

counts = defaultdict(Counter)
for previous, following in zip(sequence, sequence[1:]):
    counts[previous][following] += 1
print(counts["the"]["order"])
```

On that third pass, substitute the two words into the second line to read it as `counts["the"]["order"] += 1`. The first pair of brackets selects the tally headed “the”. The second selects the entry for “order”. The instruction `+= 1` adds one to its current value. For this single sentence the example prints 1. In the full trainer the program creates the tallies once and keeps them across all four sentences. Row 1 of the training table shows the first update. Row 3 shows what happens when the program reaches the same pair in another sentence.

**Where does the first zero come from?** The trainer uses Python’s `defaultdict` to create an empty tally when it encounters a preceding word for the first time. Each tally is a `Counter`, which supplies zero for a word it has yet to count. The same addition therefore works on the first observation and every later one.

## Conditional probability

If the previous word is “the”, how often was the next word “order”? Look only at the four occasions when “the” occurred. Two were followed by “order”, so the model gives “order” a two-in-four chance with its default settings. This is a **conditional probability**. The condition, here the word “the”, tells us which observations to count.

```text
P(order | the) = 2 / 4 = 0.50
P(record | the) = 1 / 4 = 0.25
P(evidence | the) = 1 / 4 = 0.25
```

Read the first line as “the probability of `order` given that the previous token is `the`”. The four examples account for all the choices after `the` in this model, so the probabilities total 1, or 100%. They describe the next piece of text. They say nothing about whether an order record is true.

You can reproduce the default result with ordinary division. Take the count for “order”, two, and divide by the total after “the”, four. The result is one half. The helper also supports an experiment in which you give common words more or less weight. It does this by taking the logarithm of each count and passing the numbers to a function called `softmax`. At the default setting the exponential inside that function undoes the logarithm, so you get the same shares you calculated by hand. [Lesson 1.5](05-neural-models.md#scores-and-probabilities) works through how scores become shares.

## Select, append and repeat

**Decoding** is the procedure for selecting output tokens from a model's probabilities. The example uses **greedy decoding**, selecting the highest-probability next token. Equal probabilities are resolved alphabetically so the result is reproducible. From `<START>`, the output is:

```text
check the order
```

Follow the choices by hand first. After `<START>`, every example has `check`. After `check`, every example has `the`. At that point the program compares three possible next words and picks `order`. It then reads the counts for `order`, rather than using the counts for `the` again.

Which word should the program choose after “the”? “Order” has the largest share, 0.50. The Python line uses `min`, which selects the smallest value. To see why that works, put a minus sign in front of each share. Now −0.50 comes before −0.25, so “order” still wins. If two shares tie for first place, the word itself is the second part of the comparison and alphabetical order settles the tie. The small function introduced by `lambda` supplies these two comparison values for each word.

After `order`, the next token is `<END>`, so generation stops. A hard token bound provides a second stopping condition. With a bound of two, the result is `check the`, and the stop reason is `length_limit`. A stopped response is not necessarily a completed response.

An alternative is **sampling**, drawing a token according to the distribution. It can produce different continuations from the same trained model. This lab uses greedy decoding to make the first trace easy to reproduce. It does not claim that every deployed model uses greedy decoding.

## Temperature changes selection conditions

**Temperature** is a setting that controls how far apart the probabilities are before the program chooses a token. In this example, the probabilities at temperature one are 50%, 25% and 25%. At 0.5, the calculation uses weights of 4, 1 and 1, making `order` about 67% (four out of six). At 2 it uses weights of about 1.41, 1 and 1, putting `order` at about 41%. The less common choices gain a larger share in the second case. The first choice still comes first.

Temperature does not introduce evidence or check truth. In this greedy implementation, the highest-ranked token remains the same for these positive temperatures. The distribution changes even though the selected result does not. A more varied sampled response would not be evidence of improved judgement.

The lab requires a finite positive temperature and rejects zero. Its default greedy decoder is a separate selection rule. Provider interfaces can define temperature differently; no provider interface is being called here.

## Failure and alternatives

Suppose you type “refund”. None of the training sentences uses that word, so there is no tally to open. This trainer raises an error. One possible design would fall back to how common each word is across the whole collection when the specific tally is missing. That switch to less specific evidence is called **backoff**. Another design could give possible pairs a small starting allowance before counting examples. That is one form of **smoothing**. Either design needs a rule about which words the program knows.

A longer-context n-gram model uses more previous tokens but requires more observed combinations. A neural model instead learns distributed numerical representations that can generalise beyond an exact pair table. Lesson 1.5 explains that distinction without pretending the tiny example contains a transformer.

## Try a training change

Add four copies of `check the evidence` to the training list. Predict the new probability of `evidence` after `the`.

**Worked response:** the counts become five for `evidence`, two for `order` and one for `record`, totalling eight. At temperature one, the probability of `evidence` is 5/8, or 0.625. Greedy generation now selects that continuation. A change in training examples has changed the model; it has not verified anything about the delivery case.

The [organisational data discussion](../../reference/research/03-decisions.md#facts-values-and-the-alternatives-that-disappear) explains why the selection and interpretation of examples matter beyond numerical accuracy.

## Apply it to a new case

Add two sentences ending in `the record` to the four training sentences. Predict the counts and the greedy next word after `the`, then rerun training.

Record your answer before checking the solution.

### Worked solution for the new case

There are now six examples after `the`. Record occurs three times, order twice and evidence once. The greedy choice is record. This changes a text prediction, while the delivery records stay the same.

```python
new_training = lab.TRAINING_TEXT + ["check the record"] * 2
new_counts = lab.train(new_training)
assert dict(new_counts["the"]) == {"order": 2, "record": 3, "evidence": 1}
assert lab.generate(new_counts)["text"] == "check the record"
```

## What to remember

The model counts token pairs, divides by the total for the current token, then selects and appends one piece at a time. Changing the examples changes the probabilities.

## What this means for the business process

When a draft repeatedly suggests the same explanation, inspect the examples and the rule for choosing outputs. Keep the source checks separate. A familiar explanation can be favoured by the material used for training even when today's evidence does not support it.

For the research behind this design choice, read [Facts, values and the alternatives that disappear](../../reference/research/03-decisions.md#facts-values-and-the-alternatives-that-disappear).

## Next lesson

The counting example shows how a model generates language. Next you will prepare the records that constrain what a Harbour draft can reasonably say. [Lesson 1.4: Prepare evidence and construct a request](04-evidence-pipeline.md).
