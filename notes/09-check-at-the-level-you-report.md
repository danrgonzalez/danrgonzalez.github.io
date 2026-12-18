---
title: "Check at the level you report"
description: "A validation check that runs on totals can pass while the parts it summarizes are wrong. Run each check at the level where numbers are published, and replay it over history to see what it would have missed."
date: 2026-12-18
order: 9
---

Validation checks tend to run wherever they were convenient to write: on a total, a region, a group of markets, a national figure. Reports often go out at a finer level than that. When they do, a check can pass while the numbers people actually read are wrong.

My rule is to run each check at the level where the numbers are published. When that isn't possible, the check has to say which level it really covers.

## How totals hide errors

Two things let a total look right while its parts are wrong.

**Errors cancel.** Take a group of three equal-sized markets, A, B and C. A check compares each group's share of some attribute with an external benchmark and passes within one point. The benchmark shares are 40%, 50% and 60%, so the group's benchmark is 50%. Your estimates are 44%, 50% and 56%. The group comes out at exactly 50%, and the check passes. But if each market is reported on its own, two of the three published numbers are four points off.

**Big parts dominate.** In a group where one market holds most of the weight, a small market can be badly wrong without moving the total. A market with 5% of the group's weight that is ten points off moves the group by half a point, inside almost any tolerance.

Neither is a rare edge case. Both happen whenever the parts are uneven, and they almost always are.

## Find the reporting level

Start from what consumers see, not from what the pipeline computes.

- List the breakdowns that are published or queryable: geography, demographic cells, time periods.
- The finest of those is the level the check has to cover.
- Do the same for time. A check on quarterly totals says little about a weekly report.

Watch for products whose reporting level changes. When a product moves from regional to local reporting, the old checks keep passing at the old level, and nobody notices that they no longer cover what is published.

## Replay the check over history

Before changing a check, replay it over past deliveries at both levels: the one it runs at today and the one you report at. A replay tells you things a design review can't:

- Whether the gap is real or only theoretical: did any delivered period pass at the group level and fail at the finer one?
- How often the finer check would have fired, so you know how many alarms to expect.
- What tolerance is realistic for the finer level.

Run the replay with the production check code itself. If you have to re-implement part of it, first show that your copy agrees with production on every past period. Otherwise you're testing your copy.

When the replay finds something, trace it to a root cause before you decide anything (see [Reproduce before you replace](01-reproduce-before-you-replace.md)). In my experience, the cases a finer check catches are rarely subtle. An input was read from the wrong copy of a table, a mapping changed for one area, or a filter hit one region harder than the others.

## Finer checks need their own tolerances

Small units are noisy. A fixed tolerance that suits totals will fire constantly on small markets, and an alarm that always fires gets ignored.

- **Scale the tolerance with the unit's size.** For a share estimated from n effective observations, the standard error is about √(p(1 − p)/n). Set the bound in standard errors rather than in fixed points.
- **Expect some exceedances.** With 200 markets and a two-standard-error bound, about nine will exceed it by chance in any period. Decide in advance how many are normal, and alert on more than that, or on the same unit failing period after period.
- **Use two tiers.** Fail on large deviations, and warn on moderate ones for someone to review.
- **Keep the coarse check as well.** Many small errors in the same direction can each pass the unit-level check and still add up to a shift the total check catches. Run both levels.

If a replay shows the check is too strict at the finer level, loosening it is a decision. Make it on purpose, with the people who own the method (see [Agree on the decision before the code](05-agree-on-the-decision-before-the-code.md)), not by quietly widening a threshold.

## Say what the check covers

Sometimes the finer check has to wait: the benchmark doesn't exist at that level yet, or the work isn't scheduled. Then make the coverage visible. Name the check for the level it runs at, print that level in its output, and file the finer check as known work.

A check that silently covers less than people think is worse than no check at all, because it tells everyone they don't need to look.

[← All notes](../notes.qmd){.back-link}
