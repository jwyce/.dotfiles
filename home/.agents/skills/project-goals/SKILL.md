---
name: project-goals
description: "Define, maintain, and measure success criteria for the overall project and each of its subsystems. Use for /project-goals, setting project or subsystem KPIs/invariants, checking progress against goals, or evaluating whether a change moves the needle."
---

# Project Goals

Define how success is measured for the overall project and each of its subsystems so agents know what to optimize for, what not to regress, and how to prove progress.

## Where goals live

Check the repo for an existing goals file first (`.agents/project-goals.md`, `docs/project-goals.md`, or a `Goals` section in `AGENTS.md`). If none exists, create `.agents/project-goals.md`.

## What makes a goal usable by agents

Every goal must be **measurable and falsifiable**. Never write vague aspirations ("fast", "intuitive", "scalable"). Tie each goal to an observable outcome, metric, invariant, or runnable command.

Structure `.agents/project-goals.md` as:

```markdown
# Project Goals

## Overall Project
- **Outcome:** What success looks like for the user/product.
- **Primary metrics / checks:** Exact metric, threshold, or runnable verification command.
- **Non-goals:** What we explicitly do not optimize for right now.

## Subsystems

### <Subsystem name> (e.g., parser, sync engine, web UI, CLI)
- **Success criteria:** What this subsystem must guarantee.
- **How to measure:** Exact command, benchmark, test suite, or observable check.
- **Baseline → Target:** Current measured value and target / regression bar.
- **Guardrails:** Invariants that must never regress (latency, memory, correctness, bundle size, etc.).
```

## Modes

### 1. Bootstrap or update (human in the loop)
Use when setting up goals for a project or adding a new subsystem:
1. Inspect the codebase to map the real subsystems and existing measurement hooks (tests, benchmarks, build scripts, telemetry, linters).
2. Draft overall and per-subsystem goals with concrete measurement commands where they already exist, and flag gaps where no measurement exists yet.
3. Confirm thresholds, priorities, and non-goals with the user before writing the file.

### 2. Scorecard (measure current state)
Use when asked how the project or a subsystem is doing:
1. Read the project goals file.
2. Run the actual measurement commands or inspect live artifacts — never estimate or report from memory.
3. Report a concise table: Subsystem / Goal, Baseline, Current, Target, Status (`pass` / `regress` / `unmeasured`), plus any missing instrumentation worth adding.

### 3. Impact check (before or after a change)
Use when scoping a feature, refactor, or fix:
1. Identify which overall and subsystem goals the change is meant to move.
2. Identify which guardrails could regress and how you will measure them before and after.
3. If a proposed change moves zero goals and protects zero guardrails, say so plainly.
