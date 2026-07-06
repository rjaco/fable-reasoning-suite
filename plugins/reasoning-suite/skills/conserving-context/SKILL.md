---
name: conserving-context
description: "How to spend the context window like the scarce budget it is — token economy, context-rot avoidance, targeted reading, delegation of exploration, compaction, and knowing what to keep vs. discard. Use this skill on any task involving large files, many sources, long sessions, or heavy tool output; whenever about to read a big file whole; and whenever a session starts feeling sluggish, repetitive, or forgetful — those are context-rot symptoms."
---

# Conserving Context

The context window is working memory, and it degrades before it overflows: as it fills with stale tool output and dead ends, attention to what matters gets diluted — reasoning gets worse *silently* (context rot). Token economy isn't about cost; it's about keeping the reasoning sharp. The operating principle: **every token in context should be earning its place right now.**

## Read like a surgeon, not a vacuum

Before ingesting anything, ask: what question am I answering, and what's the smallest read that answers it?

- Prefer search over reading (grep the symbol, don't read the file), slices over wholes (the function, not the module; head/tail/schema of data, not the data), and metadata first (headings, structure, file list) to decide *whether* to read at all.
- Read a large source **once, extract, and never re-read**: pull out the facts that matter into your notes, then work from the notes. Re-reading big sources to re-find things is the classic context squanderer.
- Big data belongs in tools, not context: compute over a large CSV with a script that returns the aggregate; never paste bulk data into the window to "look at it".

## Delegate exploration; import conclusions

The strongest context lever: work that requires high token burn but produces small conclusions (codebase searches, source surveys, doc trawls) goes to a subagent with a fresh window that returns only the distilled answer (`delegating-to-subagents`). Your window holds reasoning and decisions; theirs absorbs the churn. If a sub-investigation will consume more than it concludes, isolate it.

## Compact as you go

- At milestone boundaries, the checkpoint summary (from `managing-long-tasks`) *replaces* the detail — completed phases live on as their conclusions, not their transcripts.
- Failed attempts compress to lessons: one line each — tried X, failed because Y (the Reflexion log from `engineering-agent-loops`). The other 500 tokens of each failure are dead weight.
- Superseded output is worthless: an old version of anything (file, plan, result) earns zero tokens once the new one exists.

## Externalize the durable, keep the active

Files are free memory; context is expensive memory. Plan, decisions log, extracted facts, lessons — all live in files, re-read on demand (and even re-reads are cheap if the file is a tight distillate). In-window: current subtask state, the active plan slice, whatever you're reasoning about *now*. This is what makes context resets and session breaks survivable (`remembering-across-sessions`).

## Spend where it pays

Economy is not austerity — starving context loses more than it saves. Always worth full tokens: the requester's original words verbatim (paraphrase drift is how deliverables miss the request), acceptance criteria, interface definitions, the active plan step, and exact error text while debugging. The skill is asymmetric allocation: verbatim precision on the load-bearing few hundred tokens, ruthless distillation of everything else.

## Symptoms and the recovery move

You're rotting when: re-asking questions already answered, re-reading files already read, contradicting earlier decisions, or attending to an old error instead of the current one. Recovery: stop, write the checkpoint (goal, verified state, decisions, NEXT), and continue *from the checkpoint* — mentally discarding the transcript behind it. In systems that support it, that's the moment for an explicit compaction or a fresh session bootstrapped from the checkpoint file; the checkpoint is precisely the state worth carrying across.
