---
name: sanity-checking-numbers
description: "How to sanity-check any quantitative result — order-of-magnitude estimation, independent recomputation, unit and dimension checks, and plausibility bounds. Use this skill whenever producing, transcribing, or consuming numbers: calculations, data aggregations, financial figures, performance metrics, statistics in reports, or claims like \"X grew 40%\". Run it before any number reaches a deliverable — wrong numbers are the most credibility-destroying class of error."
---

# Sanity-Checking Numbers

A wrong word in a report is a typo; a wrong number is a decision made badly downstream. Numbers deserve a dedicated checking discipline because numeric errors are invisible — a figure that's 10× off looks exactly as confident as the right one.

## The independent-path rule

Never trust a number verified only by re-reading the computation that produced it — you'll re-make the same mistake. Verify via a *different* path:

- Recompute with a different method (different formula, different tool, SQL vs. pandas, spreadsheet vs. script).
- Estimate from first principles: decompose into factors you know roughly (Fermi style) and check the order of magnitude. "120 transactions × ~$150 average ≈ $18K/month" takes ten seconds and catches every 10× error.
- Check an invariant: parts must sum to the total, percentages to ~100%, averages must sit between min and max, counts must match row counts, before+delta must equal after.

Two independent paths agreeing is strong evidence. One path, re-read twice, is nearly worthless.

## Plausibility bounds before computing

Before running a calculation, write down what range would be plausible — "revenue per customer should land between $10 and $500" — and what result would make you suspicious. Why before: after seeing a number, it anchors you; almost anything looks plausible in hindsight. A pre-registered range is what lets a wrong result actually *feel* wrong.

When a result violates the bound, the rule is: **surprising numbers are bugs until proven insights.** Most "wow" numbers are joins gone wrong, duplicates, filters dropped, unit confusion, or nulls counted as zeros. Investigate the pipeline first, celebrate second — and if it survives investigation, *then* it's a finding worth leading with.

## Units, denominators, and definitions

Three chronic killers:

- **Units**: ms vs s, KB vs KiB, monthly vs annual, per-user vs per-account. Carry units through the whole computation, not just at the end.
- **Denominators**: every rate and percentage has one — name it explicitly. "Conversion rose 20%" — of visitors? signups? relative or percentage points? Half of all misleading statistics are denominator switches.
- **Definitions**: "revenue" (gross? net? recognized?), "active user" (daily? monthly? ever?). When comparing two numbers, confirm they use the same definition *before* explaining the difference between them — many "trends" are definition changes.

## Transcription is a failure point

Numbers copied between contexts (tool output → report, memory → text) drift: digits transpose, rows misalign, an old value survives an update. For any number in a final deliverable, re-check it against its source at delivery time, mechanically if possible. Never quote a number from memory of having computed it earlier in a long session — look again.

## Report numbers with their pedigree

State how each key figure was obtained and how confident it is: "computed from the raw table (verified two ways)" vs. "rough estimate, ±50%". Round to the precision you actually have — reporting "$18,614.91" when the input data is approximate manufactures false confidence; "≈$18.6K" is more honest and just as useful.
