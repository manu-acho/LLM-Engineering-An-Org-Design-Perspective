# Lesson 5.2: Retrieve current permitted evidence

[Download the matching notebook](/downloads/05-02-code-workshop.ipynb) · [Module route](README.md) · [Glossary](../../reference/glossary.md)

## What you'll learn and why it matters

Trace a search through access and date checks into a returned list of evidence. See why Harbour needs to filter before filling the shortlist.

## Business context: Harbour

An old policy can contain exactly the right search words and still be the wrong policy to use. Filtering removes candidates that fail rules such as access or date. Ranking orders the candidates that remain by relevance. In the lab, track one excluded document and one returned document; the best match among eligible records may differ from the best match before filtering.

Filter for permitted region and current policy before using textual similarity to select passages.

[Company and supply-chain context](../../HARBOUR.md) · [Module 5 business situation](../../reference/harbour-learning-journey.md#module-5)

Before reading the similarity score, find the part that keeps only permitted active records. Check the returned identifiers against those records. When none are permitted the search should return an empty list.

## Practical activity: Follow filtering and lexical ranking into the returned evidence.


### Predict and follow the values

Which tenant should every result belong to?

```python
from ai_orgdesign.case_data import POLICIES
from ai_orgdesign.labs.m05 import retrieve
hits = retrieve("delivery quantity", tenant="north", documents=POLICIES)
print([(hit["id"], hit["score"]) for hit in hits])
assert all(hit["active"] and hit["tenant"] == "north" for hit in hits)
```

Inside `retrieve`, the first selection keeps current documents for the requested region. Only then does the helper count words in the allowed texts, score overlap with the query, and return positive matches in ranked order. In the printed pairs, the first value identifies a document and the second is its score. Also inspect the number of hits. In Python, `all(...)` passes on an empty list, so it can check permission without establishing that any evidence was found.

### Complete the exercise

**Worked answer.** north. Filtering after a global shortlist could discard forbidden hits without recovering the best permitted evidence.

In the matching notebook, enter your prediction in **Quick recall check**. For a fresh problem, go to **Apply it to a new case** on this page or **Independent application: a new case** in the notebook. In your study notes, name the person receiving the result and what they would check before accepting it.

### Programming practice

Write permitted(records, tenant) to select only active records in that tenant.

Start with the placeholder in the notebook, then compare with this worked solution. The contrasting checks are part of understanding the contract.

```python
def permitted(records, tenant):
    return [row for row in records if row["tenant"] == tenant and row["active"]]

rows=[{"tenant":"north","active":True},{"tenant":"south","active":True},{"tenant":"north","active":False}]
assert len(permitted(rows,"north")) == 1
assert permitted(rows,"missing") == []
```


The [further learning guide](../../reference/further-learning.md) offers optional alternative explanations. The full shared implementation is included in the checkout; no source course is needed to run this lesson.

For a step-by-step explanation of the included helpers, see [Read the application code](../../reference/application-code-walkthrough.md). It follows the inputs, representations, provider calls, application checks and persisted work without requiring another course.

## Apply it to a new case

Rerun the search with a scope that has no permitted documents. State what should reach the prompt and what the adviser should see.

Record your answer before checking the solution.

### Worked solution for the new case

The result should contain no ineligible text. Show that no permitted evidence was found and provide a route for an authorised lookup.

```python
from ai_orgdesign.labs.m05 import retrieve

assert retrieve("delivery quantity evidence", tenant="outside-training-regions") == []
```

## What to remember

Filtering removes ineligible material. Ranking orders the remaining evidence. The returned source identifies which material was used.

## What this means for the business process

Apply scope and currency checks before selecting the top results. If nothing eligible remains, show the gap to the adviser and give them an authorised route to the source rather than letting the tool guess.

For the research behind this design choice, read [Permission and authority](../../reference/research/03-decisions.md#permission-and-authority).

## Next lesson

The next lesson asks how to judge different sources when all of them are eligible but they answer different questions. [Lesson 5.3: A knowledge assistant is also a design of authority](03-business-and-organisation.md).
