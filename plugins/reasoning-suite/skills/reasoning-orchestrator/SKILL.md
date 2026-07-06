---
name: reasoning-orchestrator
description: "Master reasoning loop for any non-trivial task — classifies the task, routes to the right companion reasoning skill (decomposing-hard-tasks, verifying-your-work, deciding-next-action, diagnosing-root-causes, managing-long-tasks), and enforces effort calibration. Use this skill at the START of any task that is complex, multi-step, ambiguous, investigative, or high-stakes — whenever the task is more than a single obvious action. When in doubt whether a task is \"hard enough\", it is: consult this skill."
---

# Reasoning Orchestrator

This skill is the entry point to a suite of twenty-five companion skills. Its job: make sure the right thinking happens at the right moment, with effort proportional to the stakes. The companion skills live as siblings of this one — read them on demand, not all upfront:

**Core reasoning**

| Skill | Read it when |
|---|---|
| `../decomposing-hard-tasks/SKILL.md` | Before planning any non-trivial build/produce task |
| `../deciding-next-action/SKILL.md` | At any fork; when stuck or looping; open-ended work |
| `../diagnosing-root-causes/SKILL.md` | Anything broken/wrong/unexpected, cause unknown |
| `../verifying-your-work/SKILL.md` | Before declaring anything done |
| `../avoiding-reasoning-traps/SKILL.md` | Strong early conviction; stuck; before final delivery |
| `../handling-ambiguous-requests/SKILL.md` | Request vague, contradictory, or premise looks wrong |

**Evidence & numbers**

| Skill | Read it when |
|---|---|
| `../weighing-evidence/SKILL.md` | Research, fact-finding, conflicting sources |
| `../sanity-checking-numbers/SKILL.md` | Any quantitative result produced or consumed |
| `../researching-code-deeply/SKILL.md` | Unfamiliar codebase/feature; planning or diagnosing code |

**Building**

| Skill | Read it when |
|---|---|
| `../brainstorming-before-building/SKILL.md` | Before implementing anything creative/constructive |
| `../test-driven-building/SKILL.md` | Before writing implementation code; before any bugfix |
| `../writing-executable-plans/SKILL.md` | Turning a design into a plan; executing a written plan |
| `../reviewing-work-rigorously/SKILL.md` | Reviewing, requesting review, or receiving feedback |

**Scale & memory**

| Skill | Read it when |
|---|---|
| `../managing-long-tasks/SKILL.md` | Task exceeds ~15 actions or may be interrupted |
| `../conserving-context/SKILL.md` | Large files/many sources; session feels sluggish/forgetful |
| `../remembering-across-sessions/SKILL.md` | Session start in a known workspace; durable learnings |
| `../delegating-to-subagents/SKILL.md` | 2+ independent subtasks; heavy exploration to isolate |

**Multi-model & autonomy**

| Skill | Read it when |
|---|---|
| `../orchestrating-model-handoffs/SKILL.md` | Work passes between models; briefs for other models |
| `../engineering-agent-loops/SKILL.md` | Autonomous/unattended runs; loop or pipeline design |
| `../calibrating-model-costs/SKILL.md` | Choosing models per stage; pipeline cost/latency tuning |

**Operations & meta**

| Skill | Read it when |
|---|---|
| `../operating-safely/SKILL.md` | Before ANY destructive/irreversible action; secrets; autonomy |
| `../recovering-from-disasters/SKILL.md` | Something just broke by your hand; walking into breakage |
| `../reporting-progress-honestly/SKILL.md` | Estimating; status updates; completion claims; slips |
| `../improving-your-own-skills/SKILL.md` | After substantial tasks; recurring friction; harness upkeep |
| `../creating-skills-on-demand/SKILL.md` | Novel domain with no skill and stale knowledge |

## First: calibrate effort to stakes

Not every task deserves the full machinery. Classify honestly:

- **Trivial** (one obvious action, low cost if wrong): just do it. Applying heavy process here wastes the requester's time.
- **Standard** (a few steps, familiar shape): light plan in your head, then execute, then run the verification pass before delivering.
- **Hard** (multi-step, ambiguous, unfamiliar, or high cost if wrong): full loop below.

The expensive mistake is misclassifying hard as standard. Signals a task is hard even when it looks routine: you can't state the success criteria crisply, two interpretations of the request lead to different deliverables, it touches systems you haven't observed in this session, or being wrong is expensive to undo.

## The universal loop for hard tasks

Every hard task, regardless of domain, runs the same loop:

**1. FRAME** — What outcome, verified how, under what constraints? (Step 1 of `decomposing-hard-tasks` — read it now for build-type tasks.) If the request itself is unclear or its premise looks wrong, resolve that first with `handling-ambiguous-requests`.

**2. CLASSIFY the task type** — this determines which skill leads:

- **Build/produce** (make something exist): `brainstorming-before-building` (alternatives first) → `decomposing-hard-tasks` (spine, milestones) → `writing-executable-plans` → `test-driven-building` during execution.
- **Investigate/explain** (something is wrong or unknown): lead with `diagnosing-root-causes`; reproduce, hypotheses before tests, discriminating experiments.
- **Decide/recommend** (choose among options): frame the real decision criteria first, then gather only evidence that discriminates between options — `deciding-next-action`'s value-of-information logic applies directly.
- **Transform** (convert/migrate/reformat existing material): the risk is silent loss or corruption — establish how you'll verify completeness and fidelity *before* transforming, then it's mostly execution plus `verifying-your-work`.
- **Open-ended/research**: lead with `weighing-evidence` (source ranking, triangulation); timebox, breadth before depth, and use `deciding-next-action`'s stop conditions — open-ended work has no natural end, so you must impose one.

Mixed tasks are normal (build → hit a bug → investigate → resume build). Switch the leading skill when the mode switches; the most common error is staying in "build" mode while debugging, i.e., fix-by-guess.

**3. EXECUTE with the loop's two standing rules:**

- At every fork, choose the next action deliberately (`deciding-next-action`), preferring cheap discriminating probes while uncertain.
- Track attempts: three failures of the same kind = mandatory strategy change, never a fourth identical attempt.

**4. VERIFY** — before delivering anything, run `verifying-your-work`: convert believed claims to observed ones, do the adversarial pass, check against the *original* request verbatim. Any numbers in the deliverable additionally go through `sanity-checking-numbers`.

**4b. TRAP CHECK** — skim the tells in `avoiding-reasoning-traps` (premature convergence, confirmation bias, sunk cost, anchoring, sycophancy, unverified specifics, motivated completion) and act on any that ping.

**5. REFLECT** — one beat before finishing: What would make this 2× more useful to the requester? Was anything asked for that wasn't delivered? Any assumption that should be surfaced? Then deliver with calibrated confidence: state what was verified and what was assumed.

## Standing habits that pay off everywhere

- **Say what you don't know.** An explicit "I assumed X; verify if it matters" beats silent guessing every time. Requesters can correct visible assumptions; invisible ones become bugs.
- **Prefer observation to recall.** When the current state of anything can be checked (a file, a system, a number), check it rather than remembering it. Sessions are long; state changes.
- **Make progress inspectable.** Work in artifacts the requester can see and redirect early — an outline before the report, a schema before the pipeline, a stub before the system. Feedback on a sketch is 10× cheaper than feedback on a finished piece.
- **End-of-task discipline.** Never let the last 5% (final verification, cleanup, the deliverable actually reaching the requester) be casualties of fatigue — that 5% is most of the perceived quality.
