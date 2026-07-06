---
name: calibrating-model-costs
description: "How to match model capability to task difficulty across a pipeline — which subtasks need the strongest reasoning model, which run fine on fast/cheap models, effort-level tuning, and the economics of verification. Use this skill when designing any multi-model or multi-agent pipeline, when choosing a model for a subagent or delegated task, when a workflow's cost or latency needs optimizing, or when deciding whether a cheap model's output can be trusted for a given stage."
---

# Calibrating Model Costs

Model selection is an economics problem disguised as a quality problem. The question is never "which model is best" — it's **where does marginal capability change the outcome, and where is it wasted?** A pipeline that runs everything on the strongest model overpays 10× for stages that don't need it; one that runs everything on the cheapest model saves pennies on stages whose errors cost hours downstream. The skill is asymmetric allocation.

## The core heuristic: pay for judgment, not for typing

Stage difficulty is set by how much *unrecoverable judgment* it contains:

- **High-judgment stages** — framing, decomposition, architecture, ambiguity resolution, writing the briefs/contracts, final review, anything whose errors *multiply downstream* — go to the strongest reasoning model. An error in the plan is inherited by every execution step; this is where capability has the highest ROI in the entire pipeline.
- **High-volume, low-judgment stages** — executing a tight brief, mechanical transforms, formatting, boilerplate, search-and-summarize with clear criteria — go to fast, cheap models. Given a good contract with acceptance criteria (`orchestrating-model-handoffs`), execution is the most commoditized stage.
- **The multiplier rule**: upstream stages deserve stronger models than downstream ones at equal difficulty, because upstream errors compound and downstream errors stay local.

## Error cost, not just error rate

A cheap model with 10% error rate is a bargain where errors are *cheap to catch* (a failing test flags it instantly) and a disaster where errors are *expensive to detect* (a subtly wrong analysis shipped to leadership). So the real selector is: **error rate × cost of an undetected error, minus what verification catches.** Which yields the central pattern:

**Cheap generation + strong verification often beats strong generation unverified.** A fast model drafting inside a harness with deterministic checks (tests, schema validation, invariant checks — `engineering-agent-loops`) plus a strong-model review of the survivors frequently matches strong-model quality at a fraction of the cost. This is *why* the harness matters: verification converts cheap tokens into trustworthy output. Corollary: money saved on generation must be partially reinvested in verification, or it wasn't saved — it was borrowed.

## Effort and escalation

- Many models expose effort levels (thinking budgets); the same asymmetry applies within a model: max effort for the judgment core, low effort for the mechanical shell.
- **Escalate on failure, don't start high**: try the cheap path with a verifier; when it fails the check twice, retry once with a stronger model *plus the failure as context* (the strong model debugging the cheap model's attempt is often better than the strong model starting cold — the failure is information). Chronic escalation on one stage means the stage is misclassified: promote it permanently.
- **Downgrade experiments**: periodically test whether a stage running on the strong model still needs it — briefs improve over time, and yesterday's judgment stage becomes today's mechanical one once the contract is sharp enough. The pipeline's cost curve should fall as its contracts mature.

## Right-size the ceremony

Latency and orchestration overhead are costs too: for a task under a few minutes of strong-model time, a multi-model pipeline costs more in handoff friction than it saves in tokens (`orchestrating-model-handoffs` — don't multi-model for its own sake). Pipelines pay off with volume, repetition, or parallelism. And keep a feedback ledger: note which stage/model pairings produced rework (`remembering-across-sessions`) — actual observed failure, not benchmark folklore, is the calibration data that matters for *your* workload.
