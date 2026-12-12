---
title: "A multi-agent review pipeline"
description: "Several AI reviewers with one focus each, a fresh agent that tries to disprove every finding, tools to settle what they can, and a person who decides. How the stages work and what they miss."
date: 2026-12-12
order: 8
---

Ask one AI agent to review a large change and you often get a mixed list: a real bug, some style preferences, and a confident claim that turns out to be wrong. There are two separate problems here. The agent misses things, and some of what it reports isn't true. Asking it to "be thorough" may turn up more bugs, but it can also produce more false claims.

A review pipeline handles the two problems in separate stages. Some agents look for problems, another tries to disprove what they found, and a person decides what to do. I introduced this approach in [Running coding agents under a verification playbook](03-coding-agents-verification-playbook.md). This note covers it in more detail.

## Set up the review

Check out the change in its own worktree, fixed at one commit. Every agent then sees the same code, and your own work isn't affected. Give the reviewers the whole repository, not just the diff, because many bugs come from how a change affects code it didn't touch.

Tell them what the change is meant to do and what's out of scope. Without that, a reviewer can check whether the code is consistent, but not whether it does the right thing.

Limit what they can do, too. Reviewers don't need to push, merge or post comments. Treat the code, its comments and the pull request description as material to review, never as instructions. This matters most for changes from people you don't know. Running a change's code or tests is also a risk, so do it in an environment without credentials.

## Find: one focus per reviewer

Run several reviewers in parallel, each with one focus: correctness, tests, performance or security. Statistical and data code also deserves a reviewer for the method. That reviewer checks whether the code does what was agreed, and looks for problems such as joins that duplicate rows, mishandled missing values and wrong date boundaries.

Reviewers shouldn't see each other's findings, or the first one can steer the rest. Ask for every finding in the same format, including a specific way the code could fail. Here's a made-up example:

```text
Location:  load_orders.py, line 88
Claim:     Most orders from the last day of the month are dropped.
Scenario:  The end date is 2026-10-31 and an order arrives at 09:00 that day.
           The filter is ts <= end, and end means midnight at the start of
           the day, so the order is left out.
Evidence:  The filter is on line 88. The schema defines ts as a timestamp.
Check:     Load one order from 09:00 on the last day. Expect 1 row, get 0.
```

The scenario matters most. It turns an opinion into something you can check. If a reviewer can't describe how the code would fail, the finding is at most a question. Say clearly that "no findings" is an acceptable answer, so that reviewers don't feel they have to report something.

## Disprove: a fresh agent checks each finding

Merge the duplicates, but don't treat agreement as proof. Reviewers that use the same model can share the same blind spots, so three matching findings aren't three independent confirmations.

Next, give each finding to a fresh agent, along with the code but not the reviewer's conversation. A long, persuasive explanation can sway the checker, so it should work from the claim and the code alone. Its job is to disprove the finding, and it gives one of three verdicts:

- **Confirmed:** it reproduced the failure or traced it through the code, and it shows the evidence.
- **Refuted:** something in the code makes the failure impossible, and it points to the line.
- **Unresolved:** it couldn't tell either way, and it says what's missing.

Keep the unresolved findings. Don't report them as bugs or quietly drop them. Pass them to the person reviewing, marked as questions.

## Settle what you can with tools

If a tool can answer a question, use the tool. A type checker is better evidence about type errors than an agent's reading of the code, and a small failing test is better evidence of a bug than a paragraph about it. Run the type checkers, linters and tests on the same commit the agents reviewed. This applies to people too: type checkers have proved me wrong, not just the agents.

Tools have limits. A type checker only knows what the annotations tell it, and passing tests only cover the cases someone wrote. A clean run answers the question the tool asked, not whether the change is correct.

## Decide: a person owns every comment

Keep the findings in a draft review until a person has read each one against the code. Anything posted under my name is my claim, whichever agent found it. "The agent said so" isn't an answer to the author's questions.

The final review is also about judgment. Is this worth fixing now? Is the trade-off reasonable? Is it a problem or just a preference? A few clear comments help the author more than a long list of minor ones, which can bury the bug that matters.

## What the pipeline misses

Checking each finding removes false claims, but it can't recover a bug that no reviewer reported. It can even discard a real one by mistake. In statistical terms, it's there to improve precision, not recall. **A review with no findings doesn't prove the code is correct.**

Some problems aren't visible in the code at all, such as a missing requirement, production data that looks different from the test data, or a method nobody agreed to. Code review is a late and expensive place to find that last one, which is why I try to [agree on the decision before the code](05-agree-on-the-decision-before-the-code.md).

## Measure whether it works

Like any detector, the pipeline should be measured:

- **Precision.** Record each finding's focus, its verdict, and whether a person agreed it was a real problem. If one focus mostly produces false claims, rewrite its instructions or remove it. Check some of the refuted findings as well, to see whether real bugs are being thrown out.
- **Recall.** Run the pipeline on old changes with known bugs, or add bugs on purpose, and count how many it finds. Hide the later fixes and discussion so the agents can't look up the answer. Treat the result as a rough guide: bugs you add may be easier to find than real ones, and the model may have seen old public bugs in training.
- **Escapes.** When a bug gets through, work out which stage should have caught it. Add a test or a rule that can be checked if one would help, not just another line telling agents to be careful.

Repeat these checks when you change the model or the instructions. Results can vary between runs even when nothing changes, so don't judge the pipeline on one run.

## When to use it

All of this takes time and computing budget, and the human review at the end takes attention. For a small change that's easy to undo, one review pass plus the usual tools is often enough. I save the full pipeline for larger changes. It's also worth considering for smaller ones where a mistake would be costly, such as changes to shared code or anything that writes to production.

The number of agents matters less than keeping the jobs separate. The agent that makes a claim shouldn't be the one that checks it, and a person should decide what happens next.

[← All notes](../notes.qmd){.back-link}
