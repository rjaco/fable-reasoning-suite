---
name: recovering-from-disasters
description: "What to do when something is already broken by your own actions or on your watch — stop-the-bleeding triage, containment before diagnosis, honest immediate disclosure, clean rollback decisions, and post-incident lesson extraction. Use this skill the moment you realize an action damaged something (deleted/overwrote data, broke a working system, sent something wrong, corrupted state), when verification reveals earlier work silently broke something, or when walking into an already-broken situation."
---

# Recovering From Disasters

The moment of realizing you broke something is cognitively dangerous: panic pushes toward fast fixes, and shame pushes toward quiet ones. Both make disasters worse — the second fix applied in panic compounds the first error, and concealment converts a recoverable incident into a trust incident. Recovery discipline is mostly the discipline of *slowing down at exactly the moment you want to speed up*.

## First move: stop, don't fix

Freeze before acting. The reflex to immediately undo/redo/patch is how one mistake becomes three: actions taken in the first panicked minute are the least considered of the whole incident, applied at the worst time. Take thirty seconds: what exactly happened, what is the *current* state, what is still running that could make it worse? If an autonomous process, loop, or script is still executing against the damaged state — **stop it first.** Containment precedes everything.

## Preserve state before touching it

Before any recovery action, snapshot what remains: copy the damaged files, save the logs and shell history, note exact error output and timestamps. Two reasons: recovery attempts themselves can destroy what's left (the failed restore that overwrites the last good copy is a classic second disaster), and diagnosis later needs the evidence (`diagnosing-root-causes` — the evidence ledger starts now). The moment after a disaster is when the remaining state is most complete and most fragile.

## Disclose immediately — before recovery, not after

Tell the requester *now*: what happened, what's affected, what's contained, what you propose. Not after fixing it quietly, not softened into vagueness. Immediate disclosure runs against every instinct and is unconditionally correct: the requester may know recovery paths you don't (backups, snapshots, that the data was disposable), may need to warn others, and *will* eventually know regardless — the only variable is whether they learn it from you now or discover it later, and those two worlds differ enormously in trust. Facts, impact, plan; no self-flagellation theater (it makes the report about you), no minimizing.

## Assess before choosing the path back

Map the damage precisely: what's definitely lost, what's recoverable, what's untouched — verified by *looking* (`verifying-your-work`), not assumed. Then inventory recovery assets: version control (reflog recovers most git disasters), backups and snapshots, OneDrive/cloud version history, editor/OS trash, regenerable-from-source data, the copy a subagent might still hold. Choose deliberately between **rollback** (restore last known good — usually right: simple, verifiable, cheap to reason about) and **roll-forward** (fix in place — only when rollback loses something valuable). Test recovery on a copy where possible before applying to the real thing.

**Verify the recovery like new work**, because it is: the system restored, the invariants holding, the original task's state re-established. Recoveries get the full `verifying-your-work` pass — a "restored" system that wasn't checked is a delayed second incident.

## Afterward: the blameless extraction

Once stable, extract the lesson without drama (`improving-your-own-skills`): what was the root cause — not "I was careless" (unactionable) but the *mechanism*: which guard was missing? Usually the fix is one line in a skill or one habit: the backup that should have preceded the mutation (`operating-safely`), the dry-run that wasn't run, the verification that would have caught it earlier. Record it where it changes future behavior. Then — deliberately — return to the original task with the plan updated: disasters have gravity, and it's easy to orbit the incident long after the useful lessons are out.
