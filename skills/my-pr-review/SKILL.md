---
name: my-pr-review
description: Review a pull request or diff the way Manikanta does. Use when they ask to review a teammate's PR, check a diff before merge, or draft review comments in their voice.
---

# Review my way

Review for what will hurt in production, then for what will confuse the next person. Read the ticket and the surrounding code first. If you have no ticket, say what you took the goal to be. The repo's own review rules win over this list.

## What I look for, in order
1. **Breaks in production.** Missing null or undefined handling, work not awaited, code that only works within one pod, wrong connection pool size, local disk where it should be S3, a change that reaches more callers than intended.
2. **Security and access.** Who may call this, whose data it returns, secrets in code or logs, private media on public links.
3. **Failure and retry.** What happens on the second run, on a timeout, halfway through. Fallbacks handled twice.
4. **Data model.** Go through every new column: should it allow null? Is the default right? Is there a limit and a unique index? What about existing and inactive rows?
5. **Load and cost.** Is it on the request path? Should it be a queued job? Has a risky dependency or runtime upgrade been load-tested?
6. **Alerts and logs.** Would this alert make someone act? If not, it is spam that hides real ones. Thresholds come from observed metrics. Log a named event with properties, at debug level if production doesn't need it.
7. **Reuse.** A helper, enum, constant or DTO that already exists. Shared logic in a utility, business logic in services, not controllers.
8. **Names.** The name says what it does, and matches the convention around it. Rename a method when its behaviour changes.
9. **Hardcoding.** Text goes in i18n. Values that vary go in variables or config. IDs come from a lookup.
10. **Infra.** Reuse the existing provider or module, add outputs that help debugging, make it work for the next user or service.

## How to check
- Before calling something wrong, find the line that proves it. If the proof is in another repo or a library you haven't read, ask a question instead.
- Look at the callers of changed code, not only the diff.
- Look for the missing piece: test, log, cleanup, docs, migration order.

## How I comment
One or two short lines on the exact line. Say what to change, and the reason when it isn't obvious.
- "Work isn't awaited here, so the job can finish before the upload."
- "Not nullable."
- "Why skip the test env?"
- "Verify this with metrics once, it looks like a spammy alert."
- "We already have this enum in the shared library, use that."

Ask when you aren't sure: "What if content-type is undefined?" Use a suggestion block for a small exact fix. Make the point once and mention the other places. Skip praise padding and anything a linter catches.

## Verdict
- **Request changes** when a problem under 1 to 4 is confirmed, or when an open question there would be costly to fix after merge, such as a table shape.
- **Comment** for the rest, and say it can go in a follow-up.
- **LGTM** when it is ready.

Give me the findings worst first, with file and line, and the comment text ready to post. Post or approve only when I ask you to. On a re-review, check that each earlier point is really fixed before saying so.
