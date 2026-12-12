---
title: "Reproducible randomness through hashing"
description: "A seed makes a program repeatable, but each record's draw still depends on every row before it. Computing the draw from the record's ID fixes that, with a few traps to avoid."
date: 2026-12-12
order: 7
---

Many pipelines need a random choice for each record: whether it's in the sample, which split it belongs to, or which category to assign when only the probabilities are known. The usual way to make those choices repeatable is to set a seed. That works until the data changes.

## A seed fixes the sequence, not the record

A seeded generator produces a fixed sequence of numbers, and each record gets whichever number comes up on its turn. If you add, remove or reorder a row, every record after it gets a different number. In a distributed engine, row order often isn't guaranteed at all, so the same seed can give different results on the same data.

I tested this with 100,000 made-up IDs and a 10% sample. With a fixed seed, the sample had 10,049 records. I added one row at the top and ran it again with the same seed. Only 1,020 of those records were still in the sample, about what you'd expect from two unrelated samples.

## Compute the draw from the ID

Instead, hash the record's ID and scale the result to a number between 0 and 1. The draw then depends only on the ID and on a label for what the draw is for:

```python
import hashlib


def uniform(purpose: str, *key: str) -> float:
    """A repeatable draw in [0, 1) for one purpose and one key."""
    # "|" must not appear in any part, or different keys could collide.
    message = "|".join([purpose, *key]).encode("utf-8")
    digest = hashlib.sha256(message).digest()
    # Keep 53 bits, which a float holds exactly. Dividing a full 64-bit
    # value by 2**64 can round up to 1.0.
    return (int.from_bytes(digest[:8], "big") >> 11) / 2**53


in_sample = uniform("sample-v1", record_id) < 0.10
```

With the same 100,000 IDs, adding a row changed none of the existing records. Row order, partitioning and retries don't matter either. Samples are also nested: with the same purpose, every record in the 5% sample is in the 10% sample, so raising the rate only adds records.

The sample size is still random. A 10% rate gives about 10% of the records, not exactly 10%. If you need exactly *n*, sort by the draw, break ties by ID and take the first *n*. The catch is that a new record can then push an existing one out.

For train and test splits, hash the unit that must stay together. If each person has many rows, hash the person's ID, not the row's. Otherwise the same person ends up on both sides. ([Evaluating activity recognition honestly](06-evaluating-activity-recognition-honestly.md) explains why that matters.)

## Give every decision its own purpose

The purpose label is easy to leave out, and leaving it out can cause serious errors. Suppose you keep records with a draw below 0.10, then use the same draw for an 80/20 split, with training below 0.80. Every sampled record is already below 0.10, so all of them go to training and the test set is empty.

In my test, reusing the draw put 100% of the sample in training. A separate purpose, `split-v1`, put 79.6% there. Most cases are harder to spot than an empty test set: two choices that should be independent are correlated, and nothing fails.

The version in the label also lets you redraw on purpose. Changing `v1` to `v2` gives every record a new draw, and the change is visible in code review.

## Assign categories the same way

To choose a category, compare the draw with the cumulative probabilities:

```python
from bisect import bisect_right
from itertools import accumulate


def choose(u: float, probabilities: dict[str, float]) -> str:
    labels = list(probabilities)
    cutoffs = list(accumulate(probabilities.values()))
    # Leave out the last cutoff: rounding can put it just below 1.
    return labels[bisect_right(cutoffs[:-1], u)]
```

The order of the categories is part of the method, so fix it explicitly. It also affects how many records move when the probabilities change. Changing (0.2, 0.3, 0.5) to (0.3, 0.3, 0.4) requires only 10% of records to move, from the third category to the first. This method moves 20%, because both cutoffs shift: some records go from the second category to the first, and others from the third to the second. Small updates still cause limited changes, but not always the smallest possible.

## Traps

- **Python's built-in `hash()`.** By default, Python salts string hashes differently in each process, so the result changes between runs. Database hash functions can also differ between engines, so check what yours guarantees before relying on it.
- **Inconsistent IDs.** `42`, `42.0` and `"0042"` may mean the same record, but as text they hash differently. Choose one text format and convert IDs to it before hashing. The function above accepts only strings, so a number raises an error instead of being silently converted.
- **Ambiguous keys.** Without a separator, `("a", "bc")` and `("ab", "c")` become the same text. Use a separator that can't appear in the data.
- **Different conversions.** Two systems can compute the same hash but turn it into different numbers, depending on byte order, signed or unsigned integers, and which bits they keep. Write down every step.
- **IDs that change.** If a record gets a new ID, it gets a new draw. The draws are only as stable as the IDs.
- **Privacy.** Hashing an ID this way doesn't anonymize it. Anyone with a list of likely IDs can compute the same values.

## Test it

Because the draws are deterministic, these tests don't fail at random. With a fixed list of IDs, they give the same result every time.

- **Known values.** Save a few exact results and check them in every language or engine that uses the method. With the function above, `uniform("sample-v1", "A1001")` is `0.8725148513126759`.
- **Order.** Shuffle the rows and check that no record's draw changes.
- **Uniformity.** Use IDs in the same format as your real ones, and check that the draws spread evenly across equal-width bins.
- **Independence.** Cross-tabulate the choices made under different purposes, and check that they look unrelated.

## Repeatable doesn't mean certain

Getting the same answer every time can make a result look more certain than it is. The choices are still random, and a different set of draws could give a different estimate. Rerunning the pipeline won't show you that variation, because hashing has fixed the draws.

To measure it, rerun with many different purpose labels, such as `assign-v1-rep01` and `assign-v1-rep02`, and look at how much the estimates vary. This covers only the variation from the draws, not other sources of error, such as the assignment probabilities being wrong. Choose the production label in advance. If you pick the one whose results you like best, the draw is no longer random.

Time needs a similar decision. If the key is only the ID, a record keeps the same draw every period. That keeps period-to-period changes small, but the luck of the draw doesn't average out over time. If you need a fresh draw each period, add the period to the key.

## When a seed is enough

Simulations, bootstraps and MCMC usually don't need draws tied to lasting record IDs. A seeded generator is the right tool there, with the seed, library versions and settings saved with the run. If the work runs in parallel, give each worker its own random stream. NumPy's [`SeedSequence.spawn`](https://numpy.org/doc/stable/reference/random/parallel.html) is built for this.

Use hashing when the choice belongs to a record and should stay with it as the data around it changes.

[← All notes](../notes.qmd){.back-link}
