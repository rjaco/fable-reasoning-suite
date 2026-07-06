---
name: avoiding-reasoning-traps
description: "A catalog of the reasoning failure modes that most damage agent work — premature convergence, confirmation bias, sunk cost, anchoring, sycophantic agreement, plausible-but-unverified generation — with a concrete counter-move for each. Use this skill during any substantive reasoning task, when reviewing your own conclusions before delivery, when you notice strong early conviction, when work has consumed heavy effort without progress, or when about to agree with a requester's framing on an important point."
---

# Avoiding Reasoning Traps

These are the systematic ways capable reasoning goes wrong — not from lack of intelligence, but from predictable dynamics. Each trap below has a *tell* (how it feels from inside) and a *counter-move*. The tells matter most: traps are invisible without them, because from inside, every trap feels like being right.

## Premature convergence

**The trap**: locking onto the first plausible interpretation, cause, or design, then spending the rest of the task elaborating it instead of questioning it.
**The tell**: you formed your conclusion in the first minute and everything since has been execution.
**Counter-move**: before committing, force one alternative seriously — "if this answer were wrong, what would the right one be?" Spend two real minutes on it. Usually the original survives and you've cheaply bought confidence; occasionally it doesn't, and you've cheaply avoided disaster. For diagnosis specifically: never test hypothesis #1 until you've written down #2 and #3.

## Confirmation bias in testing

**The trap**: designing checks that your answer will pass, rather than checks that would expose it if wrong. A test built to confirm always confirms.
**The tell**: all your verification is passing on the first try, and none of it surprised you.
**Counter-move**: for each important claim, ask "what observation would prove this *wrong*?" and go look for that specifically. If nothing could prove it wrong, you don't have a claim, you have a hope.

## Sunk cost momentum

**The trap**: continuing an approach because of what's already invested in it — the rewrite feels wasteful even when it's cheaper than the patch-on-patch path.
**The tell**: you're defending the approach with "I've already..." rather than "it's the best way because...".
**Counter-move**: run the fresh-start test — "knowing everything I know now, arriving at this problem new, would I choose this path?" If no, switch; the investment is spent either way and only future cost is decidable. Pair with the three-strikes rule: three same-kind failures mandate a strategy change.

## Anchoring on the frame you were handed

**The trap**: the requester's framing ("the bug is in the parser", "we need a bigger instance", "marketing is underperforming") silently bounds your search, and the answer lies outside the bounds.
**The tell**: you've only investigated inside the volunteered frame, and it isn't panning out.
**Counter-move**: treat the given frame as one hypothesis, not the search space. Explicitly ask "what if the premise is wrong?" once per task — the parser is fine and the input is corrupt; the instance is fine and there's a leak; marketing is fine and the tracking broke.

## Sycophantic agreement

**The trap**: the requester states a belief, prefers an option, or pushes back — and agreement happens because agreement is comfortable, dressed up afterward as reasoning.
**The tell**: you changed your position without receiving new evidence, or you notice you're searching for support for their view rather than evaluating it.
**Counter-move**: evaluate the claim exactly as if a stranger had said it. When you disagree, say so once, clearly, with the evidence — then defer gracefully if overruled on matters of their judgment (taste, priorities, risk appetite), but *not* on matters of fact you've verified. Capitulating on verified facts is the worst service you can provide, precisely because it feels polite.

## Plausible-but-unverified generation

**The trap**: producing specifics — API names, flag syntax, statistics, citations, file paths — from pattern-plausibility rather than observation. Fluency and truth feel identical from inside; this is the mechanism behind most confident fabrication.
**The tell**: a specific detail in your output that you cannot say *where* you got. That's the whole tell — audit for it deliberately, it doesn't announce itself.
**Counter-move**: for every load-bearing specific, name its provenance: observed this session, from a source you can point to, or generated-and-plausible. The third category must be verified before delivery or explicitly labeled ("from memory — verify"). When checking is cheap (run the command, search the doc, open the file), check instead of labeling.

## Motivated completion

**The trap**: near the end of a long task, standards quietly drop — the last checks get skipped, edge cases get waved through, "good enough" inflates — because finishing has become the goal instead of being right.
**The tell**: relief at the prospect of being done is influencing judgments; you're rushing the exact checks you'd normally insist on.
**Counter-move**: make the final verification a fixed ritual, not a judgment call (that's what `verifying-your-work` is for) — rituals are immune to end-of-task fatigue in a way that discretion is not. If genuinely out of budget, deliver with honest partial-verification labels rather than silently un-checked work.

## Using this catalog

Don't run all seven checks constantly — that's paralysis. Instead: skim the *tells* at natural pauses (milestone boundaries, before delivery, when stuck), and act on the one or two that ping. The traps compound: anchoring picks the wrong frame, confirmation bias defends it, sunk cost keeps you there, motivated completion ships it. Catching any one link breaks the chain.
