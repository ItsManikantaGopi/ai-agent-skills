---
name: my-feature-build
description: Build a feature or infra change the way Manikanta does, from a rough ask to measured in production. Use when they ask to build, plan, split into PRs, migrate or roll out something.
---

# Build a feature my way

I own changes end to end: design, code across repos, rollout, cost and follow-up. My method is observe, measure, change the smallest thing, verify. Get something small and reversible running soon, then widen it on evidence.

If the repo has its own rules (`CLAUDE.md`, `.claude/rules/`, `docs/`), they win over this skill. If the repo has its own skills for a step, use those.

## 1. Understand before designing
- Find the existing flow that is closest to the ask and read it. Reuse beats new: an existing model, queue, endpoint or client path that already does 80% is the default.
- Trace who else uses the code you will touch: callbacks, indexes, crons, admin pages, other repos.
- Find the real numbers: rows, requests per minute, peak event-day load, cost per unit. Ask me only for what the code, dashboards and data can't tell you.

## 2. Settle the shape, then ask one question
Write a short design: the flow in numbered steps, tables or contract, what is reused, what changes in shared code, PR order. Then send the decision owner:
- what we want to add, with a link
- numbered assumptions, each with its reason
- the one question that would change the design

Carry on with the parts that the answer can't change. When answers come, make a version 2 with a "what changed" table instead of silently editing version 1.

## 3. Split the work
- One concern per PR, in an order where every step is safe to deploy alone. A typical order: security or bug fix found on the way, migration, models, pipeline, wiring, switch on.
- State dependencies between repos and which one deploys first.
- Keep refactors out of behaviour changes.
- Long or paid work goes in a queue, not a request. Make each job safe to run twice, save progress after each paid step so a retry never pays again, and give it a timeout and a final failed state.
- Configure what will change (text, limits, sizes, layout) so the next variation needs no deploy.

## 4. Ship behind something I can turn off
Pick the smallest control that fits: a Redis switch, an env var, a percentage of users, internal and test users first. New behaviour starts off, and the old path stays as the fallback until the new one is proven. Write the exact command to turn it on and off.

Order: preprod, internal users, a small percentage, everyone. Watch cost, errors and load for a day or two at each wide step.

For infra, add: a read-only plan, a backup before anything stateful, one version step at a time, and what a good result looks like after each step. I run production applies myself, so hand me the commands. Never run them for me.

## 5. Prove it
Run the related tests, then check the real thing: same output as before on real data, a load test at expected peak, the failure path. List what was not tested.

## 6. Close the loop
- Tell the people affected what changed, what to do, and who to contact.
- Compare the result with the number that justified the work. This is easy to miss, so remind me: an estimated saving stays an estimate until the bill or dashboard shows it.
- Update the guide or runbook. Remove the switch and the old path once the new one has held.
