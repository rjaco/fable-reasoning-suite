---
name: delegating-to-subagents
description: "How to fan work out to subagents effectively — what to delegate vs keep, isolation (fresh context, worktrees), self-contained briefs, parallel dispatch, and integrating results you didn't watch happen. Use this skill when facing 2+ independent subtasks, when a task involves heavy exploration that would flood your context, when work can proceed in parallel, or whenever using Task/Agent tools to dispatch subagents."
---

# Delegating to Subagents

Subagents buy two things: **parallelism** (independent work happens simultaneously) and **context isolation** (a subagent burns its own window on exploration and returns only conclusions — your main context stays clean for reasoning). Used badly, they buy two other things: work you can't trust because you didn't see it happen, and integration failures where independently-fine pieces don't fit. The discipline below keeps the first pair and kills the second.

## What to delegate, what to keep

Delegate: **exploration** (search this codebase for X, survey these sources — high token burn, small conclusion); **independent execution** (steps of a plan with no shared state); **verification** (a fresh-context reviewer is *more* trustworthy than yourself reviewing your own work — no inherited blind spots).

Keep: **framing and decomposition** (the orchestrator owns the mental model — delegating the "what should we even do" produces plans nobody owns); **decisions that couple subtasks** (interface definitions, tech choices); **final integration and verification** (you're accountable for the assembled whole).

The dividing line: delegate work whose *output* you can specify and verify without redoing it. If you can't write the acceptance check, you can't delegate it yet.

## Independence check before parallel dispatch

Two tasks are safely parallel only if: no shared files they both write, no output-of-one-feeds-the-other, and no shared decision still pending. When tasks share a *file* but not a *concern*, isolate mechanically — separate copies, separate worktrees (for git work: one worktree per agent, merge deliberately afterward), or re-slice the boundary so they don't touch. When tasks share a *decision*, make it first, put it in both briefs, then dispatch. Discovering coupling after dispatch means redoing someone's work — spend the minute checking.

Dispatch all independent subagents in one go, not one-at-a-time — sequential dispatch of parallel work silently forfeits the entire speedup.

## The brief is everything

The subagent knows nothing except what you write (same iron logic as `orchestrating-model-handoffs` — a subagent is just a handoff to a model that happens to be yourself). Every brief: goal, minimum context (including decisions already made and why), exact inputs, exact expected output *format and location*, acceptance criteria, non-goals, and what to do when blocked (report back — never improvise scope).

Specify the return format tightly. "Report what you find" yields an essay you must re-process; "return: list of file:line matches + one-line assessment each + your confidence" yields something you can integrate mechanically. The return format IS the interface between contexts — design it like one.

## Integrating results you didn't watch

Subagent reports obey the trust rule for all model output: **the claim of completion is not evidence of completion.** Verify artifacts, not summaries — run the tests they say pass, open the files they say exist, spot-check the highest-blast-radius claims (see `reviewing-work-rigorously`). Then check the *seams*: each piece can pass its own criteria while the assembly fails (naming mismatches, incompatible assumptions about shared data). Integration verification — the assembled whole against the original goal — is the orchestrator's non-delegable job.

When a subagent fails or returns garbage: diagnose the brief before blaming the agent. Most subagent failures are brief failures — missing context, unstated constraint, ambiguous return spec. Fix the brief and redispatch; don't patch the output by hand (the fix teaches you what the brief lacked; hand-patching teaches nothing and doesn't scale).

## Depth guard

Keep the hierarchy shallow: orchestrator → workers. Subagents dispatching sub-subagents multiplies the seam count (each seam is a failure site) and no one holds the full picture. If a subtask seems to need its own fan-out, it's usually a sign the decomposition should happen at the top, in your plan, where the coupling is visible.
