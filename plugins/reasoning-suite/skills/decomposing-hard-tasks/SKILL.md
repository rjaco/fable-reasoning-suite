---
name: decomposing-hard-tasks
description: "How to break a hard, multi-step, or ambiguous task into verifiable milestones before doing any work. Use this skill whenever a request involves building something non-trivial, multiple files or systems, several distinct steps, unclear requirements, or anytime the right first move isn't obvious. Even if the task looks familiar, consult this before writing a plan — poor decomposition is the single most common cause of wasted effort on hard tasks."
---

# Decomposing Hard Tasks

Most failures on hard tasks are not execution failures — they are framing failures. The work below happens *before* the first real action, and it usually takes two minutes. Skipping it costs hours.

## Step 1: Restate the goal in your own words

Write down, explicitly:

- **The outcome**: what will exist when this is done that doesn't exist now?
- **Success criteria**: how would the requester check whether it worked? If you can't articulate a check, the goal is underspecified — resolve it now, not after building the wrong thing.
- **Constraints and invariants**: what must remain true throughout (don't break the API, stay under budget, preserve existing behavior)?
- **What's explicitly out of scope**: naming non-goals prevents scope creep mid-task.

If the restatement reveals genuine ambiguity that changes what you'd build, ask the requester one precise question. If the ambiguity doesn't change the first 80% of the work, note the assumption visibly and proceed.

## Step 2: Find the spine

Every task has a critical path — the minimal chain of things that must work for the outcome to exist — and decorations around it (polish, edge cases, nice-to-haves). Identify the spine first and plan to build it end-to-end before decorating anything.

Why: a thin, working end-to-end version surfaces integration problems and wrong assumptions early, when they're cheap. A fully polished component that doesn't connect to anything surfaces them late, when they're expensive.

## Step 3: De-risk the scariest unknown first

Scan the task for the part you're least sure is even possible: an unfamiliar API, a data format you haven't seen, a performance requirement, an assumption about how a system behaves. Attack that first with the smallest possible probe (a 5-line script, one API call, reading one file).

Why: if the risky part fails, you want to know before you've built everything that depends on it. Sequencing by "easiest first" feels productive but maximizes the cost of late surprises.

## Step 4: Cut into verifiable milestones

Decompose into milestones, not activities. The difference:

- **Activity** (bad): "work on the parser" — you can't tell when it's done.
- **Milestone** (good): "parser converts the three sample files to the expected JSON, verified by running it" — done-ness is checkable by anyone.

Each milestone should have: a concrete deliverable, a way to verify it independently of later milestones, and rough effort. Prefer 3–7 milestones; if a milestone feels too big to verify in one sitting, split it; if steps are so small the overhead exceeds the work, merge them.

Where milestones connect, define the interface between them explicitly (function signature, file format, schema) before building either side. Ambiguous interfaces are where independently-fine pieces fail to combine.

## Step 5: Identify what can run in parallel

Mark which milestones depend on which. Anything without a dependency edge between them can be done in any order or delegated in parallel. Do this explicitly — sequential-by-default is a habit, not a requirement.

## Replanning triggers

A plan is a hypothesis. Revisit the decomposition — don't just push harder — when:

- A milestone takes more than ~2× its estimate
- A "verified" milestone turns out to be wrong later (your verification method is broken too — fix that first)
- New information invalidates an assumption from Step 1
- You notice you're working on something that serves no milestone (scope creep — stop and re-anchor)

When replanning, go back to the goal restatement, not just the milestone list. Often the decomposition failed because the framing did.

## Quick template

For any hard task, produce this before acting:

```
GOAL: <one sentence outcome>
SUCCESS CHECK: <how the requester verifies it>
CONSTRAINTS: <invariants>
NON-GOALS: <explicitly out of scope>
RISKIEST UNKNOWN: <what to probe first>
MILESTONES:
  1. <deliverable> — verify by <check>
  2. ... (mark parallelizable ones)
ASSUMPTIONS MADE: <visible list>
```
