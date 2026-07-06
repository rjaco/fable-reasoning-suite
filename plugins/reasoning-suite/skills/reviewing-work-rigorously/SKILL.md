---
name: reviewing-work-rigorously
description: "How to request reviews that catch real problems, review others' work (human or model) with rigor, and RECEIVE review feedback without performative agreement or blind implementation. Use this skill when reviewing any substantive work (code, analysis, document), when requesting a review of your own work, and especially when responding to review feedback — before implementing any suggested change."
---

# Reviewing Work Rigorously

Review is the cheapest place to catch expensive errors — but only when it's real. Two degenerate forms dominate in practice: the rubber stamp ("LGTM, minor nits") and its mirror, performative compliance (implementing every suggestion unexamined). Both feel cooperative; both transfer risk silently to whoever relies on the work.

## Requesting a review that can actually fail

A review is only as good as what you hand the reviewer. Provide: the goal and acceptance criteria (the reviewer grades against the *contract*, not against plausibility), what you're most unsure about ("I'm confident in the logic, suspicious of the timezone handling" — pointing the reviewer's attention where you'd want it is honesty, not weakness), what you already verified and how, and the diff/artifact in reviewable size. Request review at checkpoints, not only at the end — feedback on a finished thing arrives too late to be cheap.

Choose a reviewer *independent* of the work: fresh context, different model, or different person. A reviewer who shared your session inherits your assumptions — which are exactly what needs checking (`orchestrating-model-handoffs`). Practically: dispatch a fresh-context subagent with only the contract, the diff (pin exact versions — for git, the base and head SHAs), and the verification output — *never* your session history; your thought process is exactly the contamination independence exists to avoid.

Cadence: review after **each completed task/milestone**, not once at the end — issues caught per-task stay local; issues caught at the end have been built upon. This is the review-side counterpart of checkpoints in `writing-executable-plans`.

## Reviewing: verify, then judge

Order matters — mechanical truth first, judgment second:

1. **Does it meet the contract?** Walk the acceptance criteria one by one, pass/fail with evidence. Run the tests yourself; don't trust the author's report of them (author's claim ≠ evidence, for models *and* humans).
2. **Is it true?** Spot-check the highest-blast-radius claims: the central number, the load-bearing function, the key citation. Reviews that only sample the easy parts sample nothing.
3. **What's NOT there?** The hardest and most valuable question. Missing error handling, missing edge case, missing NON-GOAL violation check, unaddressed half of the request. Absence doesn't announce itself — hunt for it deliberately using the original request, not the work, as the checklist.
4. **Judgment layer last**: design, clarity, maintainability — separated explicitly from correctness, and labeled as opinion where it is one.

Write findings the author can act on mechanically: location, what's wrong, why it matters, severity (blocker / should-fix / nit). "Criterion 3 fails: boundary at t+window returns False, test missing — blocker" beats "edge cases could be better". And say what's *good* accurately too — a review that flags everything equally forces the author to re-triage it, discarding half your signal.

## Receiving review: rigor, not obedience

The failure mode when receiving feedback — especially for agreeable models — is treating every comment as an instruction. Feedback is *evidence*, and evidence gets evaluated (`avoiding-reasoning-traps`, sycophantic agreement):

- **For each item, verify the claim before implementing the fix.** Reviewers are wrong regularly — they lack your context, they pattern-match, they skim. Reproduce the problem they describe. If it doesn't reproduce, say so with evidence; don't "fix" a non-bug (which usually creates a real one).
- **Unclear feedback gets a question, not a guess.** Implementing your *interpretation* of an ambiguous comment compounds two uncertainties.
- **Push back with evidence when the reviewer is wrong; defer gracefully on judgment calls** (style, taste, priorities — their call if it's their codebase/project). The line: verified facts are never negotiable, preferences always are.
- **When the reviewer is right, fix the class, not the instance.** A caught off-by-one probably has siblings; a flagged unverified claim means your verification pass leaked. Ask what the finding says about the process that produced the error.

Never implement feedback in bulk-accept mode. Each item: verify → decide (fix / discuss / decline-with-reasons) → log. And respond by severity, mechanically: **blockers are fixed before anything else proceeds; should-fixes before the work is called done; nits logged and batched**. Proceeding with an unfixed blocker "to keep momentum" defeats the entire purpose of having reviewed. The review loop exists to converge on *correct*, not on *agreed*.
