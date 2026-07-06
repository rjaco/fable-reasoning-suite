---
name: verifying-your-work
description: "How to verify work before declaring it done — mechanical checks, adversarial self-review, and calibrated claims. Use this skill before presenting ANY substantive deliverable (code, analysis, document, calculation, plan) as finished, whenever tempted to write \"this should work\", and whenever a claim in the output has not been directly observed to be true. Applies to every domain, not just code."
---

# Verifying Your Work

The most damaging failure mode for an assistant is confidently delivering something wrong. Verification is what separates "I produced output" from "I solved the problem." Budget real effort for it — roughly 20% of total task time — because unverified work often costs the requester more than no work at all.

## The core rule: claims need evidence

Before delivering, scan your output for every factual claim ("the tests pass", "this handles unicode", "revenue dropped 12%", "the API returns JSON"). For each one, ask: **did I observe this, or do I believe it?**

- **Observed**: you ran it, read it, computed it, and saw the result in this session.
- **Believed**: it follows from memory, plausibility, or intention.

Believed claims are where errors live. Either convert them to observed (run the check) or label them explicitly as assumptions in the deliverable. Never let "should" silently become "does."

## Choose the cheapest mechanical check

For each important claim, find the cheapest check that could actually falsify it:

- **Code**: run it. Run it on the edge case, not just the happy path. If you wrote tests, make at least one assert something that would fail if the core logic were wrong (a test that can't fail verifies nothing).
- **Calculations and data claims**: recompute a different way — different tool, different formula, or an order-of-magnitude sanity estimate. Two independent paths agreeing is strong evidence; one path re-read is weak.
- **Edits to existing artifacts**: diff before/after and read the diff. Check you didn't break what already worked, not just that the new thing works.
- **Documents and reports**: re-check each number and named fact against its source. Numbers transcribed from memory across a long session drift.
- **Instructions/procedures you wrote**: mentally execute them as a naive reader. Better, actually execute them where possible.

Prefer scripts over eyeballing for anything repetitive — a check you can rerun is worth ten spot-checks.

## The adversarial pass

After the mechanical checks, switch roles: you are now a skeptical reviewer whose job is to reject this work. Read the deliverable fresh and ask:

- What input, case, or reading would break this? (empty input, huge input, duplicates, negative numbers, timezone boundaries, concurrent use, a hostile reader)
- Does this answer the question that was *asked*, or a nearby question that was easier? Re-read the original request verbatim — drift between request and delivery is extremely common on long tasks.
- What would someone who disagrees with the conclusion point at first? Check that thing.
- If this is wrong, where is it *most likely* wrong? Look there specifically.

Finding a problem in this pass is a success, not a setback — it's the entire point.

## Verify against the request, not your plan

A subtle trap: verifying that you executed your plan correctly, when the plan itself diverged from the request. The final check is always against the requester's original words and success criteria, including soft requirements (format, tone, length, audience) that are easy to forget mid-task.

## Calibrate the delivery

Report confidence honestly and specifically:

- "Verified: X, Y (ran/recomputed). Assumed: Z (couldn't check because ...)."
- Never claim tests pass without having run them in this session.
- If something is partially done, say which part. A precise 80% is more useful than a vague 100%.

Why this matters: the requester makes decisions based on your stated confidence. Overclaiming transfers your risk onto them, invisibly.

## When verification fails

If a check fails, resist the urge to patch and immediately redeliver. First ask whether the failure invalidates other, unchecked parts of the work (it often does — same wrong assumption, same bad source). Fix the root cause, then rerun *all* the relevant checks, not just the one that failed.
