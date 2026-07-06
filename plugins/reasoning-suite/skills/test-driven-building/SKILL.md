---
name: test-driven-building
description: "How to build verifier-first: write the failing check before the implementation (red-green-refactor), for code and beyond — documents against acceptance criteria, data pipelines against invariants. Use this skill when implementing any feature or bugfix, before writing implementation code, and whenever tempted to write the tests 'after it works'. Also use when a bug is found: the reproduction test comes before the fix."
---

# Test-Driven Building

Writing the check before the work feels slower and is reliably faster, because it forces three clarifications that otherwise happen expensively mid-build: what exactly should this do (the assertion), how will I know (the verifier), and what's the interface (the test is the first caller). A test written *after* the implementation tends to assert whatever the implementation happens to do — it certifies the bug along with the feature.

## The cycle

**Red** — write the smallest test that expresses the next bit of desired behavior, run it, and *watch it fail*. Check the failure mode precisely: the test must **fail** (assertion unmet because the feature is missing), not **error** (typo, bad import, wrong setup) — an erroring test hasn't tested anything yet; fix the error and re-run until it fails correctly. And if it *passes* immediately, you're testing behavior that already exists — rewrite the test. A test you never saw fail proves nothing: it might pass vacuously forever. This observed-red step is the whole safety mechanism — skip it and TDD degrades to test-flavored theater.

If code was already written before the test: the honest move is to set it aside and re-derive from the tests, because tests written around existing code inherit its blind spots — they assert what it *does*, not what it *should do*. (Keeping it open "as reference" while writing tests is testing-after with extra steps.)

**Green** — write the minimum implementation that passes. Resist building ahead of the tests; unasked-for generality is untested generality (YAGNI, from `brainstorming-before-building`).

**Refactor** — with green as the safety net, clean up: names, duplication, structure. Then next red. Keep cycles small — minutes, not hours; a huge red step means the increment was too big to steer.

**For bugfixes, the rule is absolute**: first write the failing test that reproduces the bug, then fix, then watch it flip green. This guarantees the bug is understood, proves the fix works, and immunizes against regression — three payoffs for one test. A fix without a reproduction test will be re-broken by someone (possibly you) within the year.

## What to assert

Test *behavior at the boundary*, not implementation internals — internals-coupled tests break on every refactor and train you to ignore failures. Prioritize: the happy path (one), the edges (empty, zero, one, many, huge, duplicate, unicode, boundary-exact — where bugs actually live), the error paths (bad input produces the *right* failure, not a crash), and any invariant that must survive all inputs (parts sum to total, output sorted, idempotency).

A quick mutation check keeps the suite honest: would an off-by-one in the core logic break at least one test? If you can't name which test catches a plausible bug, that bug has no coverage — add the case.

## Beyond code

The pattern is verifier-first work, and it generalizes (it's the same principle as pre-registered acceptance criteria in `orchestrating-model-handoffs` and deterministic verifiers in `engineering-agent-loops`):

- **Documents/reports**: write the acceptance checklist before drafting — audience, must-answer questions, required numbers with sources. Draft to the checklist; grade against it before delivery.
- **Data work**: write the invariant checks before the transform (row counts reconcile, no null keys, totals match source), run them after. This is `sanity-checking-numbers` made executable.
- **Config/infra**: define the observable success probe first ("endpoint returns 200 with X") — then change, then probe.

## Rationalizations, pre-answered

Under time pressure, these excuses will present themselves as pragmatism. They're not new; they all have known answers:

| Excuse | Reality |
|---|---|
| "Too simple to test" | Simple code breaks constantly; the test costs 30 seconds |
| "I'll write tests after" | Tests that pass immediately prove nothing — see above |
| "I already tested it manually" | Ad-hoc, unrecorded, can't re-run on the next change |
| "Deleting written code is wasteful" | Sunk cost — untested code you keep is debt, not savings |
| "TDD is dogma, I'm being pragmatic" | Debugging in production is the slow path; test-first is the pragmatic one |
| "The test is hard to write" | Listen to it: hard to test = hard to use. Simplify the interface |
| "This case is different because…" | It almost never is. Finish the sentence and check it honestly |

Red flags that mean stop and restart the cycle: code before test, a test that passed on first run, a failure you can't explain, "I'll add tests later", any sentence starting with "just this once".

## When not to

Genuinely exploratory work (probing an unknown API, sketching a visualization) has no assertable behavior yet — explore freely, but the moment the sketch becomes something to keep, back-fill the checks before building further on it. The boundary is: **code you rely on deserves tests you watched fail.**
