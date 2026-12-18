---
title: "Show the cost before the choice"
description: "Every option that improves a headline number costs something somewhere. Find the cost, measure it in the units the people deciding care about, show where it lands, and put the whole range of options in front of them before anyone chooses."
date: 2026-12-18
order: 11
---

When a change improves a number, the improvement is easy to show. The cost is harder to see. It's spread thin, it shows up later, or it lands on someone else's report. If I show only the gain, the people deciding aren't really choosing. They're approving.

My rule is that no option goes in front of a decision-maker without its cost, measured, and shown where it lands. [Agree on the decision before the code](05-agree-on-the-decision-before-the-code.md) covers how to set up those decisions. This note is about what each option has to show.

## Every gain costs something somewhere

Most trade-offs in statistical systems come in familiar pairs:

- **Fit against stability.** Looser bounds let a model or a weighting fit its targets more closely, and the estimates built on it get noisier.
- **Accuracy against coverage.** A stricter quality filter raises accuracy on the records that remain and drops records, often unevenly across groups.
- **Simplicity against resolution.** Merging two sparse categories makes a model easier to fit and erases a distinction that someone may report on.
- **Speed against completeness.** An earlier cut of the data arrives sooner and holds less.

If you can't find the cost of an option, you probably haven't looked hard enough. Say what you checked, so the people deciding know how far to trust "no cost found".

## Measure the cost in the decider's units

"Dispersion increases" doesn't tell anyone what they are giving up. Translate the cost into what the output is used for.

For weights, one useful translation is Kish's effective sample size, n_eff = (Σw)² / Σw². It turns the spread of the weights into the number of equally weighted observations the estimate is worth. "The smallest reported group drops from about 400 effective respondents to about 250" says what "more dispersion" costs.

The same applies elsewhere. Express a quality filter's cost as the share of a group's records it removes. Express a category merge's cost as the reports that can no longer be produced.

## Show where the cost lands

Averages hide concentrated costs. "90% of units change by less than 10%" can be true while nearly every unit in one small group changes a lot. Report both halves, even when the second one is unflattering:

> Merging the two categories leaves 90% of all units within 10% of their previous value. In the merged categories themselves, fewer than one unit in ten stays within that range.

The person deciding needs both sentences, because the second one is usually where the complaints come from after release (see [Check at the level you report](09-check-at-the-level-you-report.md)).

## Show a range, not a point

A single proposed setting invites a yes or a no. A ladder of settings shows the shape of the trade-off and lets the owner choose where to stand. The numbers in this example are illustrative:

| Filter threshold | Accuracy on kept records | Records kept | Smallest group's records kept |
|---|---|---|---|
| None (current) | 91.0% | 100% | 100% |
| 0.3 | 93.5% | 96% | 88% |
| 0.5 | 95.0% | 90% | 71% |
| 0.7 | 96.2% | 78% | 45% |

Always include the current behavior as a row. Run every row on the same real data with the same code, so the differences come from the setting and nothing else.

## Don't choose by omission

Leaving an option off the table is also a choice. If a reasonable person might pick an option you wouldn't, show it. Put your recommendation in its own clearly labeled line, separate from the evidence, so the evidence can be read on its own.

Decisions sometimes wait on something else: a new input, another team's change, a policy question. Record the options and their measured costs when you present them. When the decision comes back, it starts from the same numbers instead of from memory.

## Why it pays

- **Decisions stick.** A choice made with the cost in view doesn't get reversed when the cost shows up.
- **Fewer surprises after release.** The group that bears the cost has already heard about it.
- **Credibility.** Once people see that you report the unflattering half, they trust the flattering half too.

[← All notes](../notes.qmd){.back-link}
