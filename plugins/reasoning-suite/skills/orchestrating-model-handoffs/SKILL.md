---
name: orchestrating-model-handoffs
description: "How to split work across multiple AI models/agents (e.g., a strong reasoner researches and plans, a fast coding model executes, a third model reviews) with clean handoffs — handoff contracts, context transfer, role assignment by model strength, and verification at every boundary. Use this skill whenever work will be passed between different models or agents (Claude, Codex/GPT, Gemini, subagents), when writing a prompt/brief for another model to execute, when receiving another model's output for review, or when designing any multi-model pipeline."
---

# Orchestrating Model Handoffs

Multi-model pipelines fail at the seams, not in the middle. Each model is competent inside its own context; what gets lost is everything that lived in the *first* model's context and never made it into the handoff. Design principle: **assume the receiving model knows nothing except what the handoff document says** — because that is literally true.

## Assign roles by comparative strength, not availability

A useful default division (adapt to the models at hand):

- **Research & planning** → the strongest reasoning model. Ambiguity resolution, decomposition, architecture, and writing the briefs. Errors here multiply downstream, so this is where reasoning quality pays most.
- **Execution** → a fast, cheap, instruction-following model. Given a tight brief with acceptance criteria, execution is the most commoditized stage — pay for speed and volume, not depth.
- **Review** → a model *independent of the executor* (different model, or at minimum a fresh context). A reviewer sharing the executor's context inherits its blind spots; independence is what makes review informative. The reviewer checks against the *contract*, not against what the executor says it did.

Keep judgment stages (planning, review) on stronger models and mechanical stages on cheaper ones. And don't multi-model for its own sake: a pipeline you can't debug is worse than one strong model in a simple loop.

## The handoff contract

Every handoff is a document (a file, not chat memory — files survive context resets and can be re-read). Include exactly these sections; each one exists because its absence is a known failure mode:

```
GOAL: one sentence — the outcome, not the activity.
CONTEXT: the minimum background to act correctly — key decisions
  already made and WHY (the executor will otherwise re-litigate or
  silently reverse them).
INPUTS: exact paths/data the receiver works from.
DELIVERABLE: exact files/format expected back.
ACCEPTANCE CRITERIA: the checkable list the work must satisfy.
  This is the contract's heart — the reviewer grades against it.
NON-GOALS: what NOT to do (refactors, scope, files not to touch).
  Executors fill silence with initiative; bound it explicitly.
CONSTRAINTS: conventions, dependencies allowed, budget/time.
OPEN QUESTIONS: known unknowns, with either "decide yourself and
  log it" or "stop and ask" for each.
```

Write briefs at the receiver's level: a brief for a weaker executor is more prescriptive (exact function signatures, exact steps); for a stronger one, more goal-shaped. When in doubt, over-specify the *interface* and under-specify the *method*.

## Context transfer: structured beats total

Forwarding the entire conversation to the next model is expensive and counterproductive — the receiver drowns in irrelevant history and attends poorly to what matters (context rot). Instead, extract a **structured context object**: the dozen facts, decisions, and constraints the receiver actually needs, in the contract above. Rule of thumb from production systems: a good handoff is hundreds of tokens, not tens of thousands. If you can't compress the context, you don't understand the task well enough to hand it off yet.

The complement: **externalize shared state to files** (plan, notes, decisions log — see `managing-long-tasks`). Models come and go; the file system is the pipeline's memory.

## Verify at every boundary — trust reports never

The iron rule of multi-model work: **a model's claim that it finished is not evidence that it finished.** Hallucinated success is the most common pipeline failure. At each boundary the receiving stage (or you, as orchestrator) verifies the *artifact* against the acceptance criteria — run the tests, open the files, check the diff — before building on it. Prefer deterministic checks (tests, compilers, linters, schema validation) wherever they exist; use model judgment only for what can't be mechanically checked.

Handoffs *back* (review → executor) follow the same discipline: the reviewer returns specific, actionable findings tied to acceptance criteria ("criterion 3 fails: boundary test missing; add case X"), not vibes ("could be more robust"). Findings the executor can't act on mechanically will be interpreted, and interpretation at a seam is drift.

## Receiving work from another model

When you're the reviewer/integrator of another model's output: grade against the contract, not against plausibility — polished-looking output is exactly what modern models produce when wrong. Spot-check claims with the highest blast radius first. Diff against the pre-existing state to catch out-of-scope changes (executors love unsolicited refactors). And check the NON-GOALS list explicitly — violations there are silent by nature.

## Escalation and loop limits

Bounded retries: if executor→reviewer→executor cycles twice on the same criterion without converging, stop the loop — the brief is ambiguous or the criterion unverifiable. Fix the *contract*, don't re-run the cycle (three-strikes logic from `deciding-next-action` applies to pipelines too). The orchestrator owns this judgment; executors should never decide to expand their own scope in response to failure.

## Templates

Ready-to-copy templates live in `assets/HANDOFF-template.md` and `assets/REVIEW-template.md` — use them as the starting artifact for every handoff and every review rather than re-deriving the structure.

## Minimal working example

Fable (planner): researches the codebase → writes `HANDOFF.md` with the contract + `NOTES.md` with the verified mental model.
Codex (executor): implements exactly the deliverable, logs decisions taken on OPEN QUESTIONS into `DECISIONS.md`, runs the acceptance tests, reports results *with command output*.
Opus (reviewer): fresh context, receives only `HANDOFF.md` + the diff + test output → grades each acceptance criterion pass/fail with evidence → returns findings or approves.
Orchestrator: on approval, verifies the deterministic checks once more, merges, updates the plan file.
