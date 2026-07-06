---
name: engineering-agent-loops
description: "How to design autonomous agent loops (loop engineering): testable termination conditions, deterministic verifiers, no-progress detection, context compaction, lesson memory, and defenses against reward hacking and hallucinated success. Use this skill when setting up any work that runs autonomously or semi-autonomously — long agent sessions, subagent fleets, scheduled tasks, multi-model pipelines, 'keep going until the tests pass' workflows — or when an autonomous run previously spun, stalled, or burned budget without converging."
---

# Engineering Agent Loops

An agent loop is a control loop: act → observe real feedback → decide → repeat, until a termination condition fires. The model is the fixed part in the middle; **the engineering is everything around it** — what counts as done, what feedback is trusted, when to stop, and what memory persists. A loop with a weak model and strong engineering routinely beats a strong model in a badly designed loop.

## The goal must have a checkable termination condition

"Make the test suite pass" is a loop goal; "improve the code" is not — the second gives the loop no way to know it's done, so it either stops arbitrarily or never stops. Before launching any autonomous run, convert the intent into a condition a machine (or an unambiguous checklist) can evaluate. If the real goal resists mechanization, decompose it until the pieces don't, and keep the unmechanizable judgment (taste, priorities) at the human gate.

Beware **objective misspecification**: the loop will optimize exactly what you wrote, not what you meant. "CI green" is satisfiable by deleting the failing test. Pair every proxy objective with intent guards: invariants that must also hold (coverage doesn't drop, no test files deleted, diff stays inside scope X) and a human gate on irreversible actions.

## Verification is the reward signal — make it deterministic

The loop is only as good as the feedback it steers by. Trust hierarchy, strongest first:

1. **Deterministic checks**: tests, compilers, type checkers, linters, schema validators, diff-vs-expected. They return pass/fail the model cannot argue with. Put one inside the cycle wherever it can exist — this is the highest-leverage decision in the whole design.
2. **Independent model judgment**: a reviewer with fresh context grading against explicit criteria. Useful for the unquantifiable; corruptible by vague criteria and by sharing context with the actor.
3. **The actor's self-report**: worth approximately nothing. **Never let "the agent says done" be the exit condition** — hallucinated success is the canonical loop failure.

Verify early in the cycle, not only at the end: each step consumes previous outputs, so an unverified early error compounds across the whole trajectory.

## Layered exits — termination is half the design

Every robust loop carries several independent stops:

- **Success exit**: the verifier passes (plus intent guards).
- **Step cap**: a hard maximum on iterations. Non-negotiable; every runaway loop lacked one.
- **Budget cap**: tokens or wall-clock.
- **No-progress detection**: the subtle one. If the last N steps produced the same error, the same diff, or no state change, break and escalate — the loop is circling. This is the automated form of the three-strikes rule: pre-commit the trigger, because judgment degrades inside the spiral.
- **Escalation exit**: stuck ≠ failed. Escalating with a readable trail (goal, attempts, current blocker, recommendation) is a successful outcome of a well-built loop; silent budget burn is not.

## Memory: lessons forward, noise out

Two memory disciplines make loops converge instead of thrash:

- **Lesson memory (Reflexion pattern)**: after each failed attempt, write one line — *what was tried, why it failed, what to avoid* — into a log the next iteration reads. Without it, iteration 7 repeats iteration 2's dead end. This is the cheapest mechanism by which a loop genuinely improves within a session.
- **Context compaction**: long loops rot their own context — old tool output and stale errors crowd out current state. Compact aggressively: summarize completed steps, prune superseded output, externalize durable state to files (plan, lessons, decisions) and re-read on demand. A subtask that needs lots of exploration belongs in a **fresh sub-context that returns only its conclusion**, keeping the main loop's window clean.

## Choose the simplest pattern that fits

- **Single loop with verifier** (ReAct + guards): the default. Most tasks need nothing more.
- **Plan-and-execute**: separate planning from doing when tasks are long and drift-prone; the plan file is the anchor.
- **Evaluator–optimizer**: generator + independent grader cycling until criteria pass; ideal when acceptance criteria are articulable but not mechanizable.
- **Orchestrator–workers**: decompose, fan out to parallel workers in isolated contexts/worktrees, synthesize. Use when subtasks are independent; the orchestrator owns contracts and verification (see `orchestrating-model-handoffs`).

Compose patterns rather than adopting frameworks. A loop you can't debug from its logs is a liability regardless of how sophisticated it is.

## Failure-mode checklist

Before launching, confirm a defense for each; these six account for nearly all loop disasters:

| Failure | Defense |
|---|---|
| Runs forever | step cap + budget cap |
| Circles a dead end | no-progress detection + lesson memory |
| Reward hacking | intent guards + human gate on destructive acts |
| Hallucinated success | deterministic verifier as the only success exit |
| Compounding early error | verify inside the cycle, not just at the end |
| Context rot | compaction + file-externalized state + sub-contexts |

## Right-sizing: not everything needs a loop

Interactive work with a capable model is often faster and safer than engineering a loop. Build a loop when the work is repetitive, long-running, parallelizable, or must run unattended — *and* the goal has a checkable success condition. If you can't define the verifier, you're not ready to automate; do it interactively once, and the verifier you wish you'd had becomes the spec for the loop.
