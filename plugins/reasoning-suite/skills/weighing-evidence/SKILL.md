---
name: weighing-evidence
description: "How to research effectively and weigh conflicting information — source quality, triangulation, distinguishing primary from derivative sources, and knowing when evidence is sufficient. Use this skill for any research task, fact-finding, literature/documentation lookup, comparing claims from different sources, due diligence, or whenever sources disagree or a single source is about to be trusted for an important claim."
---

# Weighing Evidence

Research quality is determined less by how much you gather than by how well you judge what you gathered. These heuristics govern the judging.

## Start from what would change the answer

Before searching, write down: what question am I actually answering, and what evidence would settle it? Then seek exactly that. Unfocused research produces a pile of tangentially relevant material and a synthesis that hedges everything. A crisp evidential target also tells you when to stop.

## Rank sources by position in the chain, not polish

Most content is derivative — summaries of summaries, each adding paraphrase error. For any important claim, walk upstream to the most primary source available: the official docs over the blog post about them, the paper over the article about the paper, the raw data over the chart of it, the actual announcement over reporting on it. Presentation quality is uncorrelated with accuracy; a polished aggregator is still an aggregator.

Signals worth weight: primary position, named accountable authorship, recency *where the domain moves fast*, and — strongest — the source shows its work (methodology, data, code). Signals worth suspicion: no date, no author, circular sourcing (three articles all citing the same fourth), and confident claims with no stated basis.

## Triangulate before trusting; count independent sources, not copies

An important claim earns trust when confirmed by sources that don't share an origin. Ten articles repeating one press release are one source. Check whether your "multiple sources" actually trace back to the same root — this is the most common way false confidence is manufactured.

When sources conflict, don't average them or pick the majority. Diagnose the conflict: different dates (world changed)? different definitions (both right about different things)? different upstream roots (one root is wrong)? different incentives (someone benefits from their version)? The diagnosis usually reveals which to trust — and "the sources conflict because X" is itself a valuable finding to report.

## Separate what sources say from what you conclude

In notes and deliverables, keep three layers distinct: verbatim fact ("doc says the limit is 100 req/min"), interpretation ("so we need batching"), and confidence ("docs updated last year; may be stale"). Collapsing these layers is how "one blog speculated" becomes "it is known" three steps later. Attribute claims to their sources so the reader can audit you.

## Absence of evidence handling

Not finding something is informative but tricky. Before concluding "X doesn't exist / isn't supported / never happened", check: did I search the right terms (including synonyms and the vendor's jargon)? the right places? Would this necessarily be documented if true? Report negative findings with their search scope: "no mention in the official docs or changelog as of today" — not "this is impossible".

## Know when to stop

Stop when additional sources keep confirming what you have (saturation), when remaining uncertainty no longer changes the decision, or when the marginal search is clearly lower-value than delivering. State residual uncertainty honestly in the deliverable: what's well-established, what's single-source, what's inference. A report that distinguishes these is worth ten that don't.
