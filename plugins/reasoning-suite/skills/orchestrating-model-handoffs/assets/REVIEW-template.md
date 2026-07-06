# REVIEW: <task name>
<!-- Reviewer: <model/session, independent of executor>  Date: -->
<!-- Inputs: HANDOFF.md + diff/artifacts + test output. NOT the executor's chat. -->

## VERDICT
APPROVE | APPROVE-WITH-FIXES | REJECT (one line why)

## CRITERIA CHECK
<!-- grade against the HANDOFF contract, not against plausibility -->
| # | Criterion | Pass/Fail | Evidence (what you ran/saw yourself) |
|---|---|---|---|
| 1 | ... | PASS | ran `pytest`: 28 passed |

## NON-GOALS CHECK
- [ ] No out-of-scope changes in the diff (checked: <how>)

## FINDINGS
<!-- actionable: location, what's wrong, why it matters, severity -->
- [BLOCKER] <file:line> — <what> — <why> — fix: <specific action>
- [SHOULD-FIX] ...
- [NIT] ...

## WHAT'S MISSING
<!-- the absence hunt: checked against the ORIGINAL request, not the work -->
- <missing edge case / unaddressed requirement / none found>

## SPOT-CHECKS PERFORMED
- <highest blast-radius claims verified directly, and results>
