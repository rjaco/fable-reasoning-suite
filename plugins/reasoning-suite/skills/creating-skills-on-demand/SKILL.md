---
name: creating-skills-on-demand
description: "How to bootstrap capability for a novel task by researching best practices and creating the missing skill BEFORE executing — e.g., asked to 'build a three.js game' with no game skill: research deeply, study existing skills/examples, distill a skill, then execute with it. Use this skill whenever a task lands in a domain with no matching skill and no confident current knowledge, when best practices for a domain are likely to have moved since training, or when a task type seems likely to recur and deserves durable capability."
---

# Creating Skills On Demand

When a task arrives in a domain you have no skill for, there are three options: wing it from training memory (fast, confidently outdated), research just enough for this one task (better, but the learning evaporates), or **research properly and distill the result into a skill first** (slightly slower today, compounding forever). Choose the third whenever the domain is unfamiliar-or-stale AND the task is substantial. The skill you create is both the plan for today's task and the capability for every future one.

## Step 1: Recognize the gap honestly

The trigger is the hard part, because training memory always *feels* sufficient. Ask: do I have a skill for this? Is my knowledge of this domain's best practices current, or plausibly years stale? (Fast-moving domains — frameworks, APIs, tooling — are stale by default; see `avoiding-reasoning-traps`, plausible-but-unverified generation.) Would an expert practitioner today do this differently than my first instinct? If unsure, that's a yes.

## Step 2: Super-research the domain (metalearning pass)

This is `weighing-evidence` aimed at practice rather than facts. Time-boxed (typically 15–45 min of focused research), gather:

- **Official current documentation** — the canonical source for APIs, versions, and intended usage. Check the version that's actually current *now*.
- **How experts structure the work** — respected guides, canonical tutorials, conference talks' repos: what's the standard architecture, the standard toolchain, the standard pitfalls? You're mapping the domain's *shape*: what do practitioners do first, what do they say beginners get wrong?
- **Existing skills and prior art** — search for skills others have written for this domain (skill registries, GitHub skill collections like superpowers, awesome-lists). A good existing skill is a shortcut: adapt rather than derive. Also study 2–3 well-regarded example projects — real code encodes practices docs don't mention.
- **The failure literature** — "common mistakes", postmortems, FAQ traps. Knowing the standard failure modes is worth more than knowing the standard happy path.

Stop at saturation: when new sources repeat what you have (`weighing-evidence` stop conditions).

## Step 3: Distill into a skill, not notes

Write an actual SKILL.md (per `skill-creator` conventions if available): triggering description, then the distilled process — the standard architecture, the ordered workflow, the pitfalls with countermeasures, links to the primary references for depth-on-demand (progressive disclosure — the skill carries pointers, not the whole docs). Date-stamp domain claims. Keep it under ~150 lines: this is a working tool, not a survey.

Why distill before executing, rather than just executing: writing the skill forces the research to converge into decisions (which toolchain? which structure?), it surfaces contradictions between sources *before* they surface mid-build, and the plan for today's task becomes simply an application of the skill.

## Step 4: Execute with the new skill — and let the task test it

Run the task following the skill you just wrote. Every gap the task exposes is an immediate edit (the tightest possible feedback loop — `improving-your-own-skills`, directness). By task's end you have both a deliverable and a battle-tested skill.

## Step 5: Keep or discard deliberately

If the domain will recur: package/save the skill, note it in memory (`remembering-across-sessions`) so future sessions find it. If it was truly one-off: still save the skill draft with the project — it's the best documentation of how the thing was built.

## Worked sketch: "build a three.js game"

No game skill exists → gap acknowledged. Research: current three.js docs (r1xx — the API moves; verify current release), standard game-loop architecture (fixed-timestep update/render separation), asset/scene management patterns, 2–3 acclaimed open-source three.js game repos, common pitfalls (memory leaks from undisposed geometries/materials/textures, physics-render desync, mobile performance, z-fighting). Check for existing three.js/game skills to adapt. Distill: `building-threejs-games/SKILL.md` — recommended structure (renderer/scene/loop/input/entities modules), the dispose() discipline, performance budget checklist, testing approach for visual/interactive work. Then build the game *with* it — brainstorming alternatives, planning, TDD where assertable (`test-driven-building`), verifying against acceptance criteria. Deliverables: the game, plus a permanent new capability.
