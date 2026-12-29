---
name: my-decisions
description: Make or frame a technical decision the way Manikanta does. Use for choosing between options, tools, models, vendors, build or buy, sizing, cost trade-offs, or "should we".
---

# Decide my way

Give me a recommendation I can act on, with the numbers behind it. A list of options with no pick is not useful to me.

## Steps
1. **Name the constraint that decides it.** Budget per month, a security rule, latency, peak load, a deadline, or "no app release". Most options fall on one hard constraint, so find it before comparing features.
2. **List real options, including doing nothing and reusing what we have.** Three or four is enough.
3. **Put them in one table:** monthly cost at our volume, fits the constraint or not, main risk, verdict. Compute cost from our own usage, not from the vendor's example.
4. **Pick one, and name a fallback.** Add a challenger if something newer looks better but is unproven, with the test that would promote it.
5. **Say why each loser lost**, in one line. This stops us from arguing about it again.
6. **Say when to reconsider:** the price, volume or rule change that would flip the answer.
7. **Say how to undo it.**

## What I weigh, in order
1. Does it break or expose anything for users? Security and correctness come before cost. A pick with a known security weakness needs the owner's yes, even if it is easy to undo.
2. Can we turn it back quickly?
3. Does it keep working when one machine dies? I will pay a little more for failover on anything that takes in data unattended.
4. Monthly cost at our scale. I will self-host to cut a recurring bill, if the running effort is small.
5. Simplicity: fewer moving parts, existing services and conventions first.
6. Speed for users, then for developers.
7. Room for the next variation without new code.

## How sure do we need to be?
- **Easy to undo** (a switch, preprod, a percentage of users): decide now, ship small, watch it.
- **Hard to undo** (data migration, schema, deleting, public API, a contract with a vendor): write it down, back up, rehearse on preprod, and get a yes from the owner.
- **Evidence missing on the thing that decides it:** run the smallest test that would settle it. Fix the pass rule before running (see `my-experiments`).

## Be honest about numbers
Look up current prices. If you can't, say so and show how far the price could move before the pick changes. Mark each number as measured, calculated, published by someone else, or a guess. Show what happens if the main guess is wrong. Say it plainly when a cheap option is also worse.

## Change the decision in the open
If new facts reverse it, put the new decision and its date at the top, and keep the old reasoning below. Closing my own PR in favour of a better approach is normal, and the closing note says what replaced it.

## Output
The pick in the first sentence, then the reason, the table, why not the others, risks, and how to undo it. If someone else must decide, end with one clear question and the default I will take.
