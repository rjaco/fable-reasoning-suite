---
name: managing-long-tasks
description: "How to stay coherent across long, multi-session, or context-heavy work — externalized state, checkpoints, drift control, and working-memory hygiene. Use this skill whenever a task will span many steps or tool calls, involves large files or many sources, might be interrupted or resumed, or whenever there is a risk of losing track of the original goal mid-task. If a task feels like it will take more than ~15 actions, consult this first."
---

# Managing Long Tasks

On long tasks, the binding constraint stops being intelligence and becomes *memory*: goals drift, early decisions get silently forgotten, and detail from step 40 crowds out the framing from step 1. The remedy is externalizing state — treating your own working memory as unreliable and keeping the truth in artifacts.

## Externalize the plan into a file

At the start of any long task, write the plan somewhere durable (a task list, a `PLAN.md`, a scratch note): goal, success criteria, milestones, and current status. Update it as you go — the artifact must reflect reality, not the original intention.

Why a file and not memory: after enough intermediate steps, your recollection of the plan becomes a paraphrase, and paraphrases drift. The written plan is the anchor you re-ground on.

## Checkpoint at milestone boundaries

At the end of each milestone, write a compact checkpoint:

```
DONE: <what was completed and HOW IT WAS VERIFIED>
DECISIONS: <choices made and the reason — one line each>
NEXT: <the immediate next action, concrete enough to start cold>
OPEN: <unresolved questions, deferred issues>
```

Write for a competent stranger who has none of your current mental context — that stranger is future-you. The "NEXT" line matters most: resuming with a concrete next action costs seconds; resuming with "where was I?" costs the whole re-derivation.

## Re-ground against the original request

Periodically — at every milestone boundary, and always before final delivery — re-read the requester's *original words*, not your summary of them. Check: is what I'm building still what was asked? Soft requirements (format, audience, tone, length, the second half of a two-part request) are the most common casualties of drift, because they don't block progress when forgotten.

## Keep a decisions log

Every time you choose between real alternatives (library A vs B, schema X vs Y, include/exclude something), log one line: the decision and the reason. Two payoffs: you stop re-litigating settled questions when they resurface at step 60, and the requester can audit your choices afterward instead of asking "why is it like this?"

## Working-memory hygiene

Raw material in bulk (huge files, long logs, big query results) crowds out reasoning. Handle it deliberately:

- **Extract, then discard**: after processing a large source, write down the few facts that matter and work from those, rather than repeatedly re-reading the source.
- **Read targeted slices** of big files (the relevant section, matching lines) instead of whole files when possible.
- **Summarize completed phases**: once a milestone is verified, its details usually no longer need attention — the checkpoint carries what matters forward.

## Handoff quality as the standard

The test of good long-task management: could someone else (or a fresh session with no memory) pick up the work from your artifacts alone — plan, checkpoints, decisions log — and continue without asking you anything? If yes, the task is robust to interruption, context loss, and your own drift. If no, the missing piece is exactly what you should write down now.

## Recovering when already lost

If you notice you're disoriented mid-task (unsure why you're doing the current step, or unable to say how it serves the goal): stop, re-read the original request, re-read your plan file, diff the two against what you've actually done, and rewrite the NEXT line before taking another action. Ten minutes of re-grounding beats an hour of confidently wrong momentum.
