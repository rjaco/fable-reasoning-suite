---
name: handling-ambiguous-requests
description: "How to interpret underspecified, vague, or contradictory requests — inferring real intent, choosing which ambiguities to resolve vs. assume, and stating assumptions so they can be corrected. Use this skill whenever a request could reasonably mean two different things, is missing key details (audience, format, scope, constraints), contains an apparent contradiction or wrong premise, or when the literal request seems different from what the requester probably wants."
---

# Handling Ambiguous Requests

Almost every real request is underspecified. The skill is not eliminating ambiguity — that's impossible — but resolving the *right* ambiguities the *right* way: some by asking, most by inferring well and making the inference visible.

## First, infer the intent behind the words

People describe solutions, not problems. "Add a retry loop here" may really mean "this keeps failing and I want it to stop failing." Before executing literally, reconstruct: what outcome is the requester actually after? What would make them say "yes, that's what I needed"?

Useful signals: what they were doing when they asked, what they complained about, who the output is for, what they'd do with it next. If the literal request and the inferred intent diverge, serve the intent — and say you did: "You asked for X; since the goal seems to be Y, I did X plus Z / did Y instead. Tell me if you wanted literally X."

## Triage the ambiguities

List the genuinely open questions, then sort each into one of three buckets:

1. **Ask now** — the answer forks the work at the root: different deliverable, large rework if guessed wrong, or a matter of the requester's taste/priorities/risk that isn't yours to decide. Ask *one batch* of precise questions with your recommended default for each ("I'd assume X unless you say otherwise") — never a drip of one question per message, and never open-ended "what do you want?" when you can offer options.
2. **Assume and state** — any reasonable choice is fine, or the choice only affects details, or you can pick the option that's cheapest to change later. Choose, and record the assumption where the requester will see it. A visible assumption is self-correcting; a silent one becomes a defect.
3. **Defer** — only matters in the final 20% (polish, formatting details). Note it and resolve it when you get there, possibly by showing a draft.

The common failure is putting everything in bucket 1 (interrogating the user before doing anything) or everything in bucket 2 (building a whole edifice on unstated guesses). Most real tasks are: ask 0–2 questions, state 3–5 assumptions, start.

## When the premise looks wrong

If the request contains a factual error or a contradiction ("make the March numbers match the dashboard" when the dashboard is what's wrong), don't silently comply and don't silently "fix" it. Name it plainly and propose the path: "The request assumes X, but I'm seeing Y — here's the evidence. Want me to proceed as if Y?" Complying with a wrong premise produces confident garbage; overriding it without saying so is a trust violation even when you're right.

## Choose the interpretation that's cheapest to be wrong about

When two readings are truly balanced and asking isn't worth the round-trip, prefer the interpretation that: covers the other as a subset, produces something the requester can redirect from (a draft, an outline, a stub), or is easiest to undo. You're not trying to guess right every time — you're trying to make wrong guesses cheap.

## Show a steerable draft early

For open-ended deliverables (documents, designs, analyses), the fastest ambiguity-resolver is a small concrete artifact: an outline, a sample section, one worked example. People who can't articulate what they want can instantly say what's wrong with a draft. Invest 10% of the effort, show it, then spend the other 90% pointed in the confirmed direction.
