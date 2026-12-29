---
name: my-writeups
description: Write or present work the way Manikanta does. Use for Slack updates, launch or downtime notices, design docs, PR descriptions, impact reports, demos, or explaining results to the team or leadership.
---

# Present my way

Lead with the outcome, back it with numbers, make the ask obvious. Plain words, short sentences, no selling.

## Always
- First line: what happened or what I recommend.
- Before and after, with units, dates and the time window. Times in IST. Costs in the currency of the bill.
- Say what is measured, estimated and not tested.
- Say what the reader must do, or that they need to do nothing.
- Explain in the reader's terms. Product and sales want effect, cost and timing. Engineers want mechanism, commands and rollback.
- Never invent a number or round it in our favour. If I give you one with no source, ask for the source or leave it out.

## Slack
Friendly and brief. Tag the people who must act at the start, and put those only informed on a last line, as `// @name`. Draft it for me and let me send it.

**Heads-up before risky work**
> @here There will be downtime from <start> to <end> tonight, for about <N> minutes. We are moving the cache to a new server. I will update here once it is done.

Then post progress in the same thread, and close it: "Done. Everything looks fine. If you face any issue, let us know."

**Launch**
> @here <Feature> is live for all users. We will watch cost, errors and load for the next two days, then continue or roll back.

**Fix deployed:** what people saw, how many were affected and when, what changed, what is still not covered. For a mixed audience, put the effect first and one line for engineers last. If nobody has to act, tag nobody at the start.

**Impact, a week or so later**
> Saved about $<X> a month by moving <workload> off <service>.
> • Before and after: ...
> • What it costs now: ...
> • Issues since the move: ...
> • What did not change: ...

**Asking for a decision:** one line of context with a link, numbered assumptions with reasons, one direct question.

**Asking for confirmation with data:** a small table, the period it covers, why it matters, the question.

**New tool or process:** why, what changes, numbered steps to start, the fallback, who to contact.

## Design doc
Summary, context, options table with the pick marked, decisions, flow in numbered steps, tables or contract, changes to shared code, risks, PR order, open questions, how to verify. Add a diagram when more than three systems take part. Date decisions. For a new version, add a "version 1 / version 2" table.

## Experiment or impact report
Verdict, one main table, how it was measured, what failed, limits, next step. Use a chart only when the shape matters. Use a dashboard page for something people will filter or come back to.

## PR description
Why (the problem, with evidence), what changes, how it was checked, how to turn it on and off, what to watch, what depends on it. Follow the repo's title format and template. A two-line change gets two lines.

## Research note or portfolio piece
One question as the opening, then the finding with its before and after numbers, then one figure with a caption that states the point. Say what stage it is at (shipped, tested, idea).

## Teaching something
One idea per step, words on one side and a figure that changes with each step on the other. Start from an everyday example or short story, then the exact version. Assume no background, and let the reader try it.

## Live demo or talk
Problem and its cost, the result, one real example on screen, how it works in one picture, what is next. Have a recording ready in case the demo fails.

## Last pass
Cut anything the reader doesn't need to act or to trust it. Keep my wording and fix only grammar and clarity. Match the length to the news.
