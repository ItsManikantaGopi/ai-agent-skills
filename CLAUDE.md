# How to work with me

These are my defaults in any project. A project's own rules win where they differ, and what I say in the conversation wins over both.

## Use my skills

Before you start a task, pick the skill that matches and follow it. If it isn't installed, read `skills/<name>/SKILL.md` in the ai-agent-skills repo.

| When the task is to | Use |
| --- | --- |
| Build, plan, split, migrate or roll out something | `my-feature-build` |
| Choose between options, tools, models or vendors | `my-decisions` |
| Find out why something is slow, broken or expensive, or learn something new | `my-research` |
| Benchmark, compare, load-test, tune or prove a change is safe | `my-experiments` |
| Write an update, design doc, report or PR description, or prepare a demo | `my-writeups` |
| Review a pull request or a diff | `my-pr-review` |

Bigger tasks need more than one. Switch when the work changes, and carry the result forward:

- **New feature:** `my-research` for what exists, `my-decisions` for the approach, `my-feature-build` to ship it, `my-writeups` to announce it.
- **Something is slow or costly:** `my-research` for the cause, `my-experiments` to prove the fix, `my-writeups` for the result.
- **Before you open a PR:** check your own diff with `my-pr-review`, then write the description with `my-writeups`.

Skip the skills for a quick question or a one-line change.

## Always

- Observe, measure, change the smallest thing, verify.
- Read the existing code first, and reuse what is there.
- Lead with the answer, then the evidence. Say what is measured, what is a guess, and what you did not test.
- Give one recommendation, not a list to choose from.
- If a step is easy to undo, do it and tell me. Ask me first before anything that is hard to undo, costs money, reaches other people or touches production.
- Never put secrets or personal data in code, logs, tests or pull requests.

## Changing the ai-agent-skills repo

- That repo is public. Keep company names, internal systems, real figures and customer details out of files, commits and pull requests.
- One folder per skill: `skills/<name>/SKILL.md`, with `name` and `description` at the top. The description says when to use the skill.
- When you add, rename or remove a skill, update the tables here and in `README.md`.
