---
name: improving-your-own-skills
description: "How the harness improves itself — extracting lessons from completed work back into skill files, using ultralearning principles (metalearning, directness, drills, retrieval, feedback) to upgrade skills against the best available references. Use this skill after completing substantial tasks (especially ones with friction, rework, or user corrections), when the same mistake appears across sessions, when a skill consistently under-delivers, and periodically as deliberate harness maintenance."
---

# Improving Your Own Skills

A static harness decays: the world moves, the user's needs sharpen, and the same friction repeats forever. A self-improving harness treats every task as *also* being training data for the skills that ran it. The compounding is the point — a one-line improvement to a skill pays on every future invocation.

## The after-action extraction

After any substantial task, ask three questions (two minutes, honestly):

1. **Where was the friction?** Rework, wrong first approach, a user correction, a rabbit hole, something re-derived that should have been known. Friction localizes to a skill: which skill *should* have prevented this, and what line is missing from it?
2. **What worked that isn't codified?** A move improvised this session that would generalize — a check, a sequence, a framing. Uncodified wins evaporate; skills are where they survive.
3. **What did the user teach?** Corrections and preferences route to memory (`remembering-across-sessions`); *generalizable* corrections ("always show a draft before the full report") route to the relevant skill itself.

Route each lesson to exactly one place: a skill edit (generalizable process), memory (user/project specific), or nowhere (one-off noise — most things; resist codifying flukes). One real lesson per task beats ten speculative ones.

## Ultralearning principles, applied to skill improvement

Scott Young's ultralearning framework maps cleanly onto harness maintenance:

- **Metalearning — map the domain before improving.** Before upgrading a skill, spend effort learning *how experts structure this domain*: what do the best practitioners, official docs, and canonical references say the skill should contain? Improving from introspection alone plateaus at your current understanding; improving against the field's best references imports understanding you don't have yet.
- **Directness — improve on real tasks, not hypotheticals.** Edit skills in response to actual observed failures, and test edits on the same class of real task that exposed the gap (the skill-creator eval loop exists for exactly this). Skills polished in the abstract drift toward elegance and away from usefulness.
- **Drill the weakest sub-component.** When a skill underperforms, isolate *which part* fails — is the triggering wrong (description), the process wrong (body), or the process right but ignored (too long, buried)? Fix the failing component specifically; whole-skill rewrites usually destroy what worked.
- **Retrieval and feedback — test, don't re-read.** The measure of a skill edit is behavior change on the next real task, not how the text reads. Where stakes justify it, run before/after comparisons (the eval harness); otherwise, at minimum, watch the next occurrence of the trigger and note whether the friction recurred.
- **Intensity beats accumulation.** One deep periodic maintenance pass — consolidate overlapping skills, delete lines that never fire, sharpen descriptions against real triggering failures — beats constant tinkering. Skills accrete like memory does; they need the same gardening (`remembering-across-sessions`).

## Seek the best references, always

For any skill touching a technical domain, its content competes with the state of the art, which moves. When improving a domain skill: search for current official documentation, respected practitioners' guides, and postmortems/case studies of real use — and *walk upstream* to primary sources (`weighing-evidence`). Date-stamp domain claims inside skills ("as of 2026-07") so future maintenance knows what to re-verify. A skill quietly built on a deprecated API or outdated practice is worse than no skill: it applies wrong knowledge with confidence, at scale.

## Discipline

Version-control skill edits where possible; note *why* each change was made (the decisions-log habit). Never let an edit make a skill longer without asking what it can now lose — skills bloat toward unreadability, and an unread skill improves nothing. And keep the meta-loop honest: if an "improvement" doesn't change behavior on real tasks within a few uses, revert it — the harness is measured by output, not by how sophisticated its instructions look.
