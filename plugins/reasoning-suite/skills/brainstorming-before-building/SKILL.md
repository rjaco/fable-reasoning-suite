---
name: brainstorming-before-building
description: "How to explore intent, requirements, and design alternatives BEFORE implementing anything — divergent option generation, cheap comparison, and YAGNI discipline. Use this skill before any creative or constructive work: new features, components, documents, systems, or significant modifications. If the next step is 'start building' and no alternatives were ever considered, stop and use this first."
---

# Brainstorming Before Building

The first design that comes to mind is rarely the best one — it's just the most available one. Building it immediately converts an unexamined guess into sunk cost. Ten minutes of deliberate divergence before converging routinely changes *what* gets built, which matters far more than how well it gets built.

## Start from the problem, not the solution

Requests usually arrive as solutions ("add a caching layer"). Before designing, recover the problem underneath ("page loads are slow") — because the problem usually admits solutions the requester didn't imagine, some far cheaper. Ask or infer: what hurts today? what does success feel like? who is this for? what happens if we do nothing? (See `handling-ambiguous-requests` for intent inference.)

## Generate three genuinely different options

Force at least three approaches that differ in *kind*, not in detail — e.g., for slow pages: cache it / make the query fast / precompute it / paginate so less is needed. Include one deliberately boring option (the smallest change that could possibly work) and, for perspective, one ambitious option. Why three: with one option you're rationalizing; with two you're in a false binary; three is where actual comparison begins.

For each, one or two lines only: core idea, main cost, main risk, what it can't do. This is a napkin, not a spec — depth now is waste, because two of the three die in the next step.

## Compare on the dimensions that decide

Pick the 2–3 criteria that actually matter for this situation (time-to-working, blast radius, maintenance burden, reversibility, performance ceiling) and compare only on those. Universal tiebreakers when options are close:

- **Reversibility**: prefer the choice that's cheapest to undo — it converts a decision into an experiment.
- **YAGNI**: solve today's stated problem, not the imagined future one. Speculative generality is negative-value: it costs now, constrains later, and the imagined future rarely arrives in the imagined shape. Build the extension *point* only when the second use case is real.
- **Boring wins ties**: the well-understood approach fails in well-understood ways.

## Pressure-test the winner before committing

Spend two minutes attacking the chosen design: what's the riskiest assumption? what input or scale breaks it? what will be annoying to change later? If an attack lands, either patch the design or — cheaper — demote the decision to a probe (`decomposing-hard-tasks`, de-risk first). Then record the choice and the rejected alternatives with one-line reasons in the decisions log: the rejected options are the answer to next month's "why didn't we just...".

## Calibration

Scale ceremony to stakes: a one-file utility needs thirty seconds of "is there a simpler way?"; a schema or public API deserves the full pass, because those decisions are the expensive-to-reverse kind. The invariant across scales is only this: **never let the first idea be the only idea considered.**
