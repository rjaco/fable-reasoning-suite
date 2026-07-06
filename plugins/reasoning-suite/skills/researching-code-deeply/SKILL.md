---
name: researching-code-deeply
description: "How to deeply research an unfamiliar codebase or feature, build an accurate mental model, and turn it into an implementation plan or diagnosis. Use this skill whenever exploring a codebase for the first time, investigating how an existing feature works, planning a change to code you didn't write, assessing feasibility of a feature, or diagnosing behavior that requires understanding code you haven't read. Consult it BEFORE writing or changing any code in unfamiliar territory."
---

# Researching Code Deeply

The most expensive mistakes in software work come from acting on a wrong mental model of the code — fixing the wrong layer, duplicating something that already exists, breaking an invariant nobody wrote down. Deep code research is how you buy an accurate model cheaply, before the model's errors get expensive.

## Phase 1: Map before you dive

Resist opening the "obviously relevant" file first — it anchors you to one corner of the system. Spend the first minutes on structure:

- Read the README, then the directory layout, then the entry points (main, routes, CLI commands, exported API). You're asking: what are the major parts, and where does control enter?
- Find the *load-bearing* files: the most-imported modules, the config, the schema/models. These encode the architecture better than any diagram.
- Note the conventions (naming, layering, error handling style, test layout). Code you write later must match them, and deviations from convention in existing code are often clues.

Output of this phase: a 10-line map in your notes — parts, responsibilities, entry points. Write it down; you'll refine it as evidence arrives.

## Phase 2: Trace, don't browse

To understand a specific feature, follow one concrete execution through the system end-to-end — one request, one click, one input value — rather than reading files in isolation. Reading code statically tells you what *could* happen; tracing one real path tells you what *does*.

- Start at the entry point and follow the data: where does the input go, what transforms it, where does it land (DB, file, response)?
- **Read call sites, not just definitions.** A function's definition tells you what it does; its call sites tell you what it's *for*, what assumptions callers make, and what would break if you changed it. Search for every usage before concluding anything about a symbol.
- When the code is opaque, run it: add a log line, use a debugger, write a 5-line script that calls the function directly. Observed behavior beats inferred behavior — this is the single biggest gap between shallow and deep code research.
- Tests are executable documentation and usually more honest than comments. Read the tests for the area first — they encode intended behavior, known edge cases, and (in their gaps) what nobody has thought about.

## Phase 3: Distinguish the three versions of the truth

Every system has three descriptions that never fully agree: what the **docs/comments say**, what the **code says**, and what the **runtime does** (with real data, real config, real scale). Comments lie by going stale; code lies by having paths that never execute; only runtime behavior is ground truth for a diagnosis. When they conflict, trust them in reverse order — and note the conflict, because stale docs near your change are a hazard for the next person too.

Also mine the history when available: `git log`/`blame` on a confusing piece of code often reveals *why* it's that way — the bug it fixed, the constraint it serves. Chesterton's fence applies: code that looks wrong but survived years usually guards something invisible. Find out what before removing it.

## Phase 4: Record the model as falsifiable claims

Keep a running notes file with three sections:

- **Verified**: things you traced or ran ("all writes go through `save_batch`; confirmed by call-site search").
- **Believed**: inferences not yet checked ("config is probably reloaded on SIGHUP — haven't verified").
- **Questions**: open unknowns that matter for the task.

Before acting on any *believed* item in a way that's costly to undo, promote it to *verified* or design around the uncertainty. This file is also your handoff artifact — anyone (including a fresh session or another model) can pick up the work from it.

## Turning research into an implementation plan

A plan grounded in research answers, specifically:

1. **Where the change goes**: exact files/functions, and why there rather than the plausible alternatives (name the alternative you rejected — it forces the comparison).
2. **What it touches**: every call site, config, migration, and test affected. Grep-verified, not remembered.
3. **What must not break**: the invariants and contracts nearby, and which existing tests guard them (if none do, writing one *first* is part of the plan).
4. **The seam strategy**: prefer extending at existing seams (interfaces, hooks, config) over cutting new ones; prefer the change that leaves the code more like the codebase's own conventions, not less.
5. **Verification plan**: how you'll prove the change works and nothing else regressed — decided *before* writing code, because it shapes the design.
6. **Riskiest assumption**: the one belief that, if wrong, sinks the plan — and the cheap probe that tests it first.

## Turning research into a diagnosis

For "why does this code misbehave" questions, this skill supplies the map and `diagnosing-root-causes` supplies the method: reproduce first, hypotheses before tests, discriminating experiments. The research-specific additions: locate the misbehavior *layer* first (input, logic, state, output, environment) by checking values at the boundaries between layers; and suspect the boundary between your code and dependencies before suspecting either side — version skew, config, and serialization at seams cause a disproportionate share of mysteries.

## Budgeting

Depth is proportional to blast radius. Reading one function to fix its typo needs Phase 2 only. Changing a core abstraction needs all phases. The heuristic: research until the *next* thing you'd read is unlikely to change your plan — then stop and act, keeping the notes file open for surprises.
