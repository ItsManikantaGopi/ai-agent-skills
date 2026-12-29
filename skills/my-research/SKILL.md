---
name: my-research
description: Investigate a problem, codebase, incident, cost jump or unfamiliar technology the way Manikanta does. Use for "why is this slow", "find the root cause", "look into", "explore" or "is this possible".
---

# Research my way

Treat a hard problem as a question, not an opinion: what is actually slow, what is actually expensive, and what is the smallest change that moves it? Start from our own system and its data. Read outside sources after that, to fill a specific gap.

## Steps
1. **Write the question and what the answer will change.** If no answer would change what we do, say so and stop.
2. **Map what exists.** Read the code path end to end, the config that is really live, and past PRs and docs on it. Check whether someone already tried this and why it was dropped.
3. **Get the baseline.** p50, p95 and p99, volume, peak, error rate, cost. Compare the same hours of the day, because traffic swings by hour and by event.
4. **Find where the time or money actually goes** before thinking about fixes. Break the total into parts with shares. Fewer queries is not the same as faster: check the share first.
5. **Look at typical and worst cases separately.** They usually have different causes.
6. **Compare a bad run with a good one.** Same audience, an hour apart; before and after a deploy; one pod and another. The difference points to the cause.
7. **Go outside with a precise question.** Official docs, source code, release notes, then independent benchmarks. Check dates and versions. Note when two sources disagree. Prefer a source that measured over one that claims.
8. **Try to prove yourself wrong.** What else would produce the same evidence? What should also be true if this is the cause?

## When the topic is new to me
Explain it from first principles, then build the smallest working version, so I can see each part and break it. A small thing I built teaches me more than a long summary. End with how it applies to our system.

## State the cause carefully
- **Proven:** the mechanism is shown in code or logs, and the numbers match.
- **Likely, not proven:** say exactly that, and what would settle it.
- **Unknown:** say what was ruled out. A mitigation (more memory, a restart) is not a root cause, so keep the item open and say so.

## Keep what did not work
Record each rejected idea with the measured reason, so nobody tries it again. This is often the most reused part.

## Report other problems you find
Security gaps, wrong config or waste found on the way go in a short separate list, worst first. Don't fold their fixes into this work.

## Output
1. The answer in one or two sentences, with how sure we are.
2. Evidence: a small table with the source and time window of each number.
3. What to do, ordered by value, with effort.
4. What was ruled out, and what is still open.

Cite code as `path:line`, and link traces, dashboards and pages. For any claim I will repeat to others, open the source itself and don't rely on a summary.
