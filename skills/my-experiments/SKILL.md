---
name: my-experiments
description: Design, run and report an experiment the way Manikanta does. Use for benchmarks, load tests, model or prompt comparisons, A/B rollouts, tuning, or proving that a change is safe.
---

# Experiment my way

An experiment exists to settle a decision. Keep it small, use real data, and accept a "no". The finding is whatever survives the second measurement.

## Before running, write down
- **The decision** it will settle.
- **Baseline and variants.** Always include what we run today. Change one thing at a time.
- **The measures:** quality, speed and cost per unit. Never only one of them.
- **The rule, with numbers.** For example: "B replaces A if it finds more bugs and at least 60% of its comments are right; if tied, the cheaper one wins." Fixing it first stops us from choosing the number we like.
- **The budget** in money and time, and what stops the run early.

## Data
- Use real production inputs, chosen to include hard cases: every language we serve, long names, missing photos, very large files.
- Get a trusted answer key: human marks, the known bug, or today's production output.
- 30 to 50 cases to choose a direction, 100 to 200 to confirm. Say so when the sample is too small to separate close results.
- Keep customer audio, photos, transcripts and phone numbers out of repos, fixtures and shared pages. Share totals only.

## Running
- Start with the cheapest version that could kill the idea. Before testing a model, check how much of the job is plain measurement that code can do exactly.
- Run baseline and variant interleaved and warm, several times each. Run the baseline against itself first: that difference is the noise, and only a bigger gap counts.
- For a refactor or speed-up, prove the output is the same: compare bytes, pixels, ordering or scores on real inputs, not only timing.
- For load, step up until something breaks. Name the first limit reached (CPU, memory, connections, vendor rate) and test at the busiest real peak plus room.
- Check that preprod is really separate from production data before writing or loading anything. Paid API calls and load on shared systems need my yes first.
- Save the script, inputs list and raw results, so it can be run again.

## Reading the result
- Report the misses, not just the average. Look at the failures one by one: they often show a broken test.
- If a result is surprisingly good, look for the mistake first.
- A test-cluster number is not a production number. Label it.
- If the idea lost, end it properly: revert to the known good setup, free the resources, and write why. "Right about capacity, wrong about latency" is a good result.

## From test to production
Go to a small percentage or internal users with an analytics flag that separates the two groups. Watch for a day or two, then widen or roll back by the rule. Check the real effect again after full rollout.

## Output
Verdict first, then the comparison table (variant, quality, speed, cost, passes the rule), the setup in three lines, what failed, limits of the test, and the next step.
