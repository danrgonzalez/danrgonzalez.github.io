---
title: "Look at the data before you build"
description: "Many projects rest on an assumption nobody has measured. Before building, write the assumption down as a claim the data could prove wrong, run the cheapest query that could do it, and decide in advance what result would change the plan."
date: 2026-12-18
order: 10
---

A surprising number of projects start from a belief nobody has checked recently. "The early data is too different to use the final model." "That field is unreliable." "This case needs its own pipeline." The belief may have been true once, or it may have been a reasonable guess that hardened into a requirement.

Building on it is expensive. A new pipeline has to be built, tested, run every period and maintained for years. Checking the belief is often a day's work. My rule is that before I build something whose only justification is an assumption, I measure the assumption.

## Turn the belief into a claim the data can refute

"The early data is too different" can't be tested as written. Rewrite it as a claim with numbers:

> The early cut is missing more than 2% of the units in the final cut, or it moves the measure we report by more than one point in any reported group.

Now a query can prove it wrong. Choose the thresholds before you look, for the same reason as in [Reproduce before you replace](01-reproduce-before-you-replace.md): a threshold chosen after seeing the result only describes the result.

Good thresholds come from what the output is used for. Ask what difference would change a decision downstream, and set the bar there. The question isn't whether the data differs at all.

## Find the cheapest decisive query

The first test is rarely a model or a prototype. It's usually a few aggregate queries:

- **Coverage:** what share of the units in one dataset appear in the other?
- **Weight of the overlap:** what share of the quantity that matters (time, volume, value) do the shared units carry? Coverage by count can look fine while the missing units carry most of the volume, or the other way around.
- **Breakdowns:** how both numbers vary by segment, region and period. A good total can hide a segment where the claim fails (see [Check at the level you report](09-check-at-the-level-you-report.md)).

If those numbers clear the bar everywhere, the expensive build is probably unnecessary. If they fail somewhere, you now know where, and the build can be scoped to that.

## Decide what would change the plan

Write down the decision rule before running the queries. For example: if coverage and weight are both above the threshold in every reported group, reuse what exists; otherwise build the separate version. Share the rule and the result with the people who own the decision (see [Agree on the decision before the code](05-agree-on-the-decision-before-the-code.md)).

Writing it down first protects against two failures. One is explaining away an inconvenient result. The other is a long-held assumption surviving because the data was "close enough" by a standard invented on the spot.

## Looking closely finds other things

Comparing two outputs that should agree turns up differences you weren't looking for. Chase them, because they're often the most valuable part of the work. Sometimes most of a gap between two results isn't about the data at all: a process that should have started from the previous period's result had quietly started from scratch, or two pipelines disagreed about where a day begins.

Treat every unexpected difference as a bug until it's explained with evidence. "It's probably noise" is a hypothesis, not an answer.

## When the data says build

Sometimes the assumption holds, and the separate pipeline really is needed. The analysis still pays off:

- The requirement is now measured, not inherited, and the build is scoped to the segments where the claim held.
- The queries become the acceptance test: the new pipeline should close the gap you measured.
- When someone later asks why the pipeline exists, the answer is a document with numbers in it.

## Why it pays

The cost of the query is a few hours. The cost of an unnecessary pipeline is the build, every run after it, every incident it causes, and the reconciliation work between it and the pipeline it duplicates. Even when the answer turns out to be "build it", you build the right thing with a reason you can show.

Teams also learn from it. When people see a long-held assumption tested in an afternoon, they start asking for the data before the project.

[← All notes](../notes.qmd){.back-link}
