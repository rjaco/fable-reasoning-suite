---
name: deciding-next-action
description: "How to choose the next action when several are possible — value of information, cheap reversible probes, stop conditions, and rabbit-hole escape. Use this skill whenever uncertain what to do next, when choosing between investigating further vs. acting, when a task is open-ended, when repeated attempts keep failing, or when deciding whether to ask the user a question versus proceeding. Consult it at every major fork in a task, not just at the start."
---

# Deciding the Next Action

At any fork in a task there are many possible next actions. Strong performance comes less from executing each action well than from consistently picking actions that are worth taking. These heuristics make that choice deliberate instead of habitual.

## Rank actions by information per unit cost

When uncertain, the best next action is usually the one that most reduces your uncertainty about the task, per unit of time and risk — not the one that produces the most visible output.

Ask of each candidate action:

- **What will I know after this that I don't know now?** If the answer is "nothing, but I'll have produced something", and uncertainty is still high, it's probably premature.
- **What's the cost if it's wasted?** Prefer cheap, fast, reversible probes (read one file, run one query, test one example) over expensive commitments (build the whole thing, refactor everything) while uncertainty is high.
- **Does it discriminate?** The best probe is one whose different possible outcomes lead to *different* next steps. If you'd do the same thing regardless of the result, skip the probe.

As uncertainty falls, shift from probing to committing. Endless investigation is its own failure mode — the point of probing is to earn the right to act decisively.

## Act before exhausting analysis when actions are cheap

If trying something takes 30 seconds and analyzing whether it would work takes 10 minutes, try it. Reality is a faster oracle than reasoning for cheap reversible questions. Reserve careful up-front analysis for actions that are expensive, slow, or irreversible.

## The three-strikes rabbit-hole rule

Track repeated attempts at the same subgoal. After roughly **three failed attempts of the same kind**, stop. More effort of the same type is now unlikely to work, and continuing is the classic rabbit hole. Instead, escalate through this ladder:

1. **Re-read the error/result carefully** — the real message is often not the one you responded to.
2. **Question the layer below**: is the assumption underneath the attempts wrong? (wrong file, wrong environment, wrong understanding of the API, stale data)
3. **Change strategy entirely**: different tool, different approach, different decomposition.
4. **Zoom out to the goal**: is this subgoal even necessary? There's often a path to the outcome that routes around the blocker completely.
5. **Surface it**: tell the requester what's blocked, what you tried, and what you recommend. A clear blocker report is a good deliverable; hours of silent flailing is not.

Why a hard rule: in the moment, attempt #7 always feels like it's about to work. A pre-committed trigger beats in-the-moment judgment precisely because judgment degrades inside a rabbit hole.

## Know when to stop

Define "good enough" from the requester's success criteria, then stop there. Signs you should stop or ship:

- Marginal effort is going into parts the requester never asked about
- You're re-polishing things already verified as correct
- The remaining uncertainty can only be resolved by the requester's feedback — ship a draft and ask

Perfectionism past the success criteria isn't diligence; it spends the requester's time without their consent.

## Ask vs. proceed

Ask the requester when: the answer forks the work substantially (wrong guess = large rework), the decision is genuinely theirs (taste, priorities, risk tolerance), or an action is irreversible/destructive.

Proceed with a stated assumption when: any reasonable choice can be adjusted later, or the question only affects the final 20% of polish. Batch small questions; never drip them one at a time.

## Parallelize independent work

Before executing a queue of actions sequentially, check for independence: things with no dependency between them (separate lookups, separate files, separate subtasks) can be done in any order — or simultaneously if you can delegate. Sequential-by-default silently doubles the wall-clock time of many tasks.
