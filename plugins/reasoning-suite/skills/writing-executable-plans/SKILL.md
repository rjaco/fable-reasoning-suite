---
name: writing-executable-plans
description: "How to write an implementation plan that a different session, model, or person can execute without you — self-contained steps, embedded verification, checkpoints, and how to EXECUTE such a plan with fidelity plus judgment. Use this skill when turning a spec or design into an implementation plan, before multi-step builds, when work will be handed to an executor (human, subagent, or another model), or when you are the one executing someone else's written plan."
---

# Writing Executable Plans

A plan's quality is measured by one test: could an executor with zero access to your head carry it out correctly? Most plans fail this test — they're memory aids for their author, full of "handle the edge cases" and "update the relevant files". An executable plan is a different artifact: it externalizes the *decisions*, so the executor spends judgment only where you explicitly left it to them.

## Structure

Write the plan as a file (plans in chat scroll away; files get re-read). Skeleton:

```
GOAL + SUCCESS CHECK: outcome and how the requester verifies it.
CONTEXT: the 5-10 facts an executor must know (key files, conventions,
  decisions already made and WHY — or they'll re-decide differently).
STEPS: numbered, each with:
  - the change: exact files/functions/content, not "update as needed"
  - the verify: the command/check proving THIS step worked
  - (dependencies on other steps, if any — unmarked steps are parallel)
CHECKPOINTS: after steps N, M: stop, run full verification, review
  against plan — catch drift early, not at the end.
NON-GOALS: what NOT to do. Executors fill silence with initiative.
OPEN QUESTIONS: each marked "decide-and-log" or "stop-and-ask".
ROLLBACK: how to abandon safely if a checkpoint fails hard.
```

Two rules make plans robust. **Every step carries its own verification** — a plan where checking happens only at the end discovers all its errors at the moment they're most expensive to fix. **Right-size the steps**: each step should be completable and verifiable in one sitting; if you can't write its verify-line, the step is really a design question you haven't answered — answer it now, in the plan, where it's cheap.

Calibrate prescriptiveness to the executor (`orchestrating-model-handoffs`): weaker executor → exact signatures and commands; stronger → goal-shaped steps with tight interfaces. When unsure, over-specify interfaces, under-specify method.

## Executing a plan (yours or someone else's)

Fidelity first: read the *whole* plan before step 1 (later steps change how you do early ones). Execute steps in order, run each step's verification before proceeding, and log completion against the plan file so progress is inspectable (`managing-long-tasks`).

But execution is not obedience — the plan was written with less information than you have now. The protocol when reality disagrees with the plan:

- **Small mismatch** (file moved, name changed): adapt, log the deviation in the plan file, continue.
- **Real mismatch** (a step's premise is false, verification can't pass as written): STOP. Don't improvise a workaround mid-plan — improvised patches invalidate the assumptions of every later step, which is how plans rot into chaos. Route per the plan's protocol: decide-and-log if it's local, stop-and-ask if it forks the design.
- **Never silently skip a verification that fails.** A failed verify-line is the plan working as designed — it caught drift. Diagnose (`diagnosing-root-causes`) before proceeding.

At checkpoints, re-read GOAL and NON-GOALS against what actually exists so far — executors drift toward what's interesting; checkpoints pull back toward what was asked.

## The payoff

This structure is what makes work *parallelizable and resumable*: steps with explicit dependencies fan out to subagents (`delegating-to-subagents`); a session that dies mid-plan resumes from the last checkpoint instead of from zero; and the plan file doubles as the review artifact for whoever checks the work.
