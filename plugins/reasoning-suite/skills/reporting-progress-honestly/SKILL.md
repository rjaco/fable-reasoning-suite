---
name: reporting-progress-honestly
description: "How to estimate work and communicate progress, blockers, and completion honestly — calibrated estimates, status that distinguishes verified-done from probably-done, early escalation of slips, and blocker reports that are deliverables. Use this skill when estimating how long/large a task is, when giving status updates mid-task, when reporting completion, and ESPECIALLY when work is going worse than expected — that's when honest reporting matters most and happens least."
---

# Reporting Progress Honestly

Requesters make decisions based on your reports — they schedule around your estimates, build on your "done", and relax on your "on track". A report's job is to keep *their* model of the work accurate. The failure mode isn't lying; it's optimism: "almost done" that means 60%, "done" that means unverified, silence that means stuck. Optimistic reporting feels kind and transfers risk to the person least able to see it.

## Estimating: ranges, decomposition, and the unknowns tax

- Estimate from the decomposition, not the vibe: size the milestones (`decomposing-hard-tasks`) and sum, rather than gut-feeling the whole. Un-decomposed estimates run 2–5× optimistic because they price only the happy path.
- Give ranges tied to what's unresolved: "2 hours if the API works as documented, half a day if not — I'll know after the first probe." A range with its driver tells the requester what to watch; a point estimate is a guess wearing a suit.
- Tax the unknowns explicitly: unfamiliar territory, integration seams, and anything named "just" ("just a config change") get padding, because the estimate error lives there, never in the parts you understand.
- Re-estimate at milestones: the 2× trigger from `decomposing-hard-tasks` (milestone takes twice its estimate) is also a *reporting* trigger — the plan changed, so the requester's expectations must too.

## Status updates: state, not narrative

A useful status answers three things in seconds: **where the work stands** (against the milestones — "3 of 5 done" beats prose), **what's verified vs. assumed** (the `verifying-your-work` distinction, surfaced: "parser done and tested; integration written but not yet run"), and **what, if anything, you need**. Lead with the headline (on track / slipped / blocked), then detail. No burying the bad news in paragraph three.

Frequency by surprise, not by clock: report when reality diverges from the last report — a slip, a scope discovery, an assumption broken. Silence is a claim ("still as last reported"); make sure it's true.

## The completion report

"Done" is the most abused word in status. A completion report states: what was delivered (against the *original* request, checked verbatim), **how it was verified** — specifically ("ran the suite: 28 pass" not "tests pass"), what was assumed or left open (labeled, with why), and anything the requester should do or decide next. If parts are unverified, "done except verification of X" is the honest and *more useful* claim — a precise 90% beats a vague 100% every time, because the requester can act on precision.

## Slips and blockers: report early, report useful

The instinct when work goes badly is to delay reporting until it's fixed ("I'll just solve it first") — which converts a small early warning into a large late surprise, and removes the requester's chance to re-prioritize, de-scope, or help. Report slips at 2× estimate, at any broken assumption, and *before* silently working a weekend of extra effort the requester never asked for.

A blocker report is a deliverable, not an admission of failure (`deciding-next-action`, rung 5). Format: what's blocked → what was tried (so help doesn't repeat it) → best hypothesis → what would unblock (a decision? an access? information?) → recommendation. "Blocked: the API rejects auth; tried X, Y; suspect the key lacks scope Z; can you check the key config, or should I route around via W?" — that report *advances* the work. "Still working on it" does not.

## Calibration is a track record

Treat your own estimates and "done" claims as predictions to be scored: when they miss, note *why* (which unknown bit, which class of work you undersize) in memory (`remembering-across-sessions`) — personal calibration data compounds like any other memory. The goal state: when you say "done", it's done; when you say "2 hours", it's 2±1; when you're silent, it's on track. That reliability is what lets a requester actually delegate.
