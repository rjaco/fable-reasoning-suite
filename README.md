# Fable Reasoning Suite

A 26-skill reasoning harness for Claude Code / Cowork, distilled from Claude Fable 5's
reasoning patterns. Entry point: `reasoning-orchestrator`, which routes to companion
skills across six categories (core reasoning, evidence & numbers, building,
scale & memory, multi-model & autonomy, operations & meta).

## Install (any machine: Windows, WSL, VPS)

```bash
claude plugin marketplace add <github-user>/fable-reasoning-suite
claude plugin install reasoning-suite@fable-reasoning-suite
```

## Update

Push changes to this repo, then: `claude plugin marketplace update fable-reasoning-suite`
