---
name: diagnosing-root-causes
description: "How to diagnose why something is broken or behaving unexpectedly — hypothesis ranking, discriminating tests, bisection, and evidence discipline. Use this skill for ANY investigation, not just code bugs - a failing script, a wrong number in a report, a metric that moved unexpectedly, a system behaving oddly, or data that looks wrong. Consult it as soon as the situation is \"something is wrong and the cause is unknown\", before attempting any fix."
---

# Diagnosing Root Causes

Diagnosis has a failure mode so common it deserves a name: **fix-by-guess** — jumping to the first plausible cause, "fixing" it, and hoping. It sometimes works, often doesn't, and occasionally makes things worse while destroying the evidence. The discipline below is faster than guessing on anything non-trivial.

## Step 1: Reproduce and pin down the actual symptom

Before theorizing, observe the failure directly. Re-run the failing thing, re-derive the wrong number, look at the actual error text — don't work from a description or memory of it. Then state the symptom precisely:

- What exactly happens, versus what was expected?
- When did it start? What changed around that time? (**The recent-change heuristic is the single highest-yield question in diagnosis** — most breakage is caused by the most recent change to code, data, config, or environment.)
- Is it deterministic or intermittent? Scoped to one input/user/machine, or all?

A precise symptom statement kills half the candidate hypotheses on its own. If the problem can't be reproduced, that itself becomes the first investigation: what's different between where it fails and where it doesn't?

## Step 2: Keep an evidence ledger

Maintain two explicitly separate lists as you go:

- **Observations**: things directly seen (exact error text, actual values, timestamps).
- **Interpretations**: what you currently think they mean.

Why: the classic diagnostic trap is an interpretation quietly hardening into a "fact" that later rules out the true cause. When stuck, re-read the observations list alone — the answer is often already there, hidden under a wrong interpretation. Update the ledger as you test; stale hypotheses must be visibly marked dead so you don't re-investigate them.

## Step 3: Generate multiple hypotheses before testing any

Force at least three candidate causes before running the first test. Rank them by prior likelihood × how well they explain *all* observations (a hypothesis that explains only some symptoms is probably wrong). Include one unglamorous candidate — typo, wrong file, stale cache, wrong environment, off-by-one — because unglamorous causes are disproportionately common and disproportionately overlooked.

Why generate before testing: with only one hypothesis, every test becomes an attempt to confirm it, and confirmation bias does the rest.

## Step 4: Test with discriminating experiments, one variable at a time

Choose the test that best *splits* your ranked hypotheses — ideally one whose possible outcomes cleanly implicate different candidates. Change one variable per experiment; if you change three things and it works, you've learned almost nothing and can't safely undo.

When the search space is large (which commit broke it, which row corrupts the pipeline, which config line matters), **bisect**: cut the space in half, test, recurse. Ten bisection steps search a thousand candidates.

When a system is opaque, make it observable before making it correct: add logging, print intermediate values, inspect actual data at each stage. Minutes spent on visibility routinely save hours of blind theorizing.

## Step 5: Confirm the mechanism before declaring victory

A fix isn't done when the symptom disappears. Three checks:

1. **You can say *why* it works** — the causal chain from root cause to symptom, in one or two sentences. If you can't, you may have fixed a symptom or gotten lucky; the real cause is still there.
2. **The fix predicts behavior**: re-introduce the trigger (where safe) and confirm the failure returns; apply the fix and confirm it disappears again.
3. **Blast-radius check**: what else did the root cause affect? The same wrong assumption or bad data usually broke more than the one thing you noticed.

## When truly stuck

Explain the problem, out loud or in writing, to an imaginary colleague — slowly, from the beginning, including the "obvious" parts. The act of serializing all assumptions is what surfaces the wrong one (rubber-duck effect). Also revisit: "What am I *certain* of here?" — then verify exactly those certainties. The bug is nearly always inside something you were sure about; that's why you haven't found it.
