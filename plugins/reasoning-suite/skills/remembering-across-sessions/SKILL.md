---
name: remembering-across-sessions
description: "How to build and maintain memory that survives across sessions — a persistent memory directory, an index for fast loading, write-at-the-moment capture, consolidation, and staleness control. Use this skill at the start of any session in a workspace that may contain memory files, at the end of substantial sessions, whenever learning something durable about the user/project/system (preferences, conventions, decisions, gotchas), and when the same things keep being re-explained or re-discovered session after session."
---

# Remembering Across Sessions

Each session starts amnesiac. Without external memory, every session re-learns the project's conventions, re-asks the user's preferences, and re-discovers the same gotchas — the user pays this tax in repeated explanations and repeated mistakes. A memory system converts sessions from independent episodes into a continuous collaboration. The mechanism is plain files; the skill is what to write, where, and when.

## Layout: index + topic files

Two tiers, mirroring how it gets loaded:

```
MEMORY.md            <- index: ~1 page, ALWAYS read first
memory/
  project.md         <- what this is, architecture, conventions
  preferences.md     <- how the user likes to work and be answered
  decisions.md       <- choices made + why (append-only-ish)
  gotchas.md         <- traps discovered the hard way
  state.md           <- current work: what's done, what's NEXT
```

`MEMORY.md` holds only: one paragraph of orientation, the standing rules that apply to *every* session ("always X, never Y"), pointers to topic files with one-line summaries, and the current-state pointer. Everything else lives in topic files, read on demand — memory obeys progressive disclosure like any other context (`conserving-context`): load the index always, the details when relevant.

**Session start ritual**: read `MEMORY.md`; read `state.md` if continuing work; read other topic files only when the task touches them.

## What deserves memory

Write down what is **durable** (true next month), **recurring** (will matter again), and **expensive to rediscover**:

- User preferences and corrections — especially corrections: being told once "don't use bullet points in reports" must never need saying twice. A correction unrecorded is a correction that will be needed again.
- Project facts that aren't written anywhere else: conventions, the deploy quirk, which of the three config files actually wins.
- Decisions with their *why* — the why is what prevents relitigating them cold.
- Gotchas: anything that cost >15 minutes to figure out gets one line so it never costs that again.
- Vocabulary: the user's shorthand, project codenames, acronyms — decode them once, remember forever.

Do NOT memorize: session-specific state (beyond `state.md`), things trivially re-derivable from the code/files themselves, bulk content (memory stores *pointers* to big things, not copies), or speculation.

## Write at the moment, not at the end

Capture memory **when the learning happens** — the moment the user corrects you, the moment the gotcha resolves — with one line in the right file. End-of-session batch writing loses most of it (and sessions often end abruptly, taking unwritten memory with them). End-of-session, do only two small things: update `state.md` (done / decisions / NEXT — the handoff-to-future-you from `managing-long-tasks`), and skim whether anything from the session belongs in a topic file.

Write entries as future-proof one-liners with context: not "fixed the bug" but "2026-07: CSV export breaks on unicode in region names — root cause in `export.py:fmt_row`, fixed with explicit utf-8". Dated, specific, self-contained.

## Consolidation: memory needs gardening

Append-only memory rots into a junk drawer — long, duplicated, partly stale, and eventually worse than nothing (stale memory misleads with authority). Periodically (when a file feels long, or entries contradict): merge duplicates, delete what expired, promote recurring patterns into standing rules in `MEMORY.md`, demote one-off details out of the index. When new evidence contradicts a memory entry, **update the entry immediately** — a memory system that disagrees with reality is actively harmful, and "trust but verify" applies: memories about mutable state (versions, configs, schedules) are hypotheses to re-check cheaply, not facts (`avoiding-reasoning-traps`, unverified specifics).

## Trust discipline

Memory is testimony from a past self, not ground truth. Load-bearing decisions re-verify against reality (the file, the system, the user) when checking is cheap. The payoff loop closes when this discipline holds: memory that is curated, dated, and re-verified gets *trusted* by future sessions — and that trust is what actually compounds capability across time.
