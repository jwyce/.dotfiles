---
name: design-principles
description: "Author, refine, apply, and eval durable project design principles used to make engineering and product decisions. Use for /design-principles, establishing or updating project principles, checking a design or PR against principles, or evaluating whether agents make the right calls."
---

# Design Principles

Maintain a compact set of durable, opinionated principles for the current project so agents (and humans) can make consistent decisions autonomously.

## Where principles live

Check the repo for an existing principles file first (`.agents/design-principles.md`, `docs/design-principles.md`, or a `Design Principles` section in `AGENTS.md`). If none exists, create `.agents/design-principles.md`.

## What makes a principle durable

A principle must resolve real forks in the road. Reject platitudes ("write clean code", "keep it fast", "be reliable"). Every principle must pass the **opposite test**: a smart engineer could reasonably argue for the opposite in a different project.

Each principle entry uses this structure:

```markdown
### <Short, memorable name>
- **Rule:** Prefer <X> over <Y>, even when <cost or temptation>.
- **Why:** The concrete failure mode or leverage this protects.
- **In this repo:** 1–2 concrete do/don't examples grounded in real code or choices here.
- **Eval:** A realistic dilemma where two options look plausible, and the exact call this principle demands.
```

Keep the list tight (usually 5–15 principles). If a rule is mechanical and enforceable by a type, lint, or test, encode it in tooling instead of prose.

## Modes

### 1. Bootstrap or refine (human in the loop)
Use when starting a project or capturing a new decision pattern:
1. Read the repo (architecture, recent commits/PRs, existing docs) to see what tradeoffs the codebase already makes.
2. Propose candidate principles grounded in actual tensions you observed — or ask 2–4 sharp, concrete "which way would you call this?" questions to surface the user's taste.
3. Write or update the principles file only with principles the user confirms. Stay in the loop early; these shape every future autonomous call.

### 2. Apply to a decision or diff
Use when reviewing a proposal, PR, or design fork:
1. Read the project's principles file in full.
2. Cite the exact principles that apply and state what choice each one implies.
3. Surface any tension between two principles explicitly and state which wins in this context.
4. If the decision exposed a recurring tradeoff not covered by any principle, propose one concrete addition at the end.

### 3. Eval and prune
Use when auditing whether agents actually follow the principles:
1. Take 3–5 realistic dilemmas from the principles' `Eval` scenarios (or recent PRs/issues).
2. Test whether a fresh agent/subagent given the principles makes the same decision the user would.
3. Sharpen any principle that produced ambiguous calls; delete any principle that never changes a decision.
