---
name: architect
description: "Sketch types, signatures, and module structure before code, then stay in the loop while implementation fills in. Use for /architect, 'architect this', 'design this', or non-trivial work where jumping to code would lock in the wrong shape."
disable-model-invocation: true
---

# Architect

Before writing code, trace every system the change touches, then sketch two different shapes for it (types, signatures, module boundaries) and pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. Redesign instead of patching if workarounds repeat.

For a large or contested design, run the **arena** skill instead of sketching alone.

## Engineering Principles

Read the relevant reference file in `references/principles/` when a trigger below applies:

**Design & Scope**
- [foundational-thinking](references/principles/foundational-thinking.md) — Choose core types and data structures before writing logic.
- [redesign-from-first-principles](references/principles/redesign-from-first-principles.md) — Rethink the design when integrating a new requirement instead of bolting on patches.
- [exhaust-the-design-space](references/principles/exhaust-the-design-space.md) — Build 2–3 competing prototypes for novel UI/architectural decisions before committing.
- [experience-first](references/principles/experience-first.md) — Choose user delight and polish over implementation convenience or raw scope.
- [laziness-protocol](references/principles/laziness-protocol.md) — Bias toward deletion and the smallest change that solves the problem.
- [subtract-before-you-add](references/principles/subtract-before-you-add.md) — Remove dead code, redundant validators, and stubs before building on top.
- [minimize-reader-load](references/principles/minimize-reader-load.md) — Collapse one-caller wrappers and shrink mutable scope.
- [build-the-lever](references/principles/build-the-lever.md) — Build a reusable script/codemod/check for non-trivial work instead of manual toil.

**Architecture & Types**
- [model-the-domain](references/principles/model-the-domain.md) — Encode stateful or branching logic as an explicit domain model/state machine.
- [type-system-discipline](references/principles/type-system-discipline.md) — Make illegal states unrepresentable, brand primitives, parse at boundaries.
- [boundary-discipline](references/principles/boundary-discipline.md) — Validate at system boundaries; trust internal types and keep core logic pure.
- [make-operations-idempotent](references/principles/make-operations-idempotent.md) — Converge to the same end state across crashes, restarts, and retries.
- [separate-before-serializing-shared-state](references/principles/separate-before-serializing-shared-state.md) — Eliminate shared mutable state before introducing locks/serialization.
- [migrate-callers-then-delete-legacy-apis](references/principles/migrate-callers-then-delete-legacy-apis.md) — Migrate callers and delete old internal APIs in the same wave.
- [outcome-oriented-execution](references/principles/outcome-oriented-execution.md) — Converge on target architecture during rewrites instead of keeping throwaway compat layers.

**Verification & Debugging**
- [prove-it-works](references/principles/prove-it-works.md) — Verify against the real artifact before declaring done, not proxies or "it compiles".
- [fix-root-causes](references/principles/fix-root-causes.md) — Trace symptoms back to the first failure point and fix it there.
- [attack-the-premise](references/principles/attack-the-premise.md) — When 2+ fixes sharing a premise fail the same gate, test the premise directly.
- [test-behavior-not-implementation](references/principles/test-behavior-not-implementation.md) — Assert observable user behavior rather than internal details.
- [sequence-verifiable-units](references/principles/sequence-verifiable-units.md) — Break multi-step work into small, independently verifiable units/commits.
- [explain-the-number](references/principles/explain-the-number.md) — Verify what a benchmark or metric actually measured before acting on it.

**Execution & Meta**
- [guard-the-context-window](references/principles/guard-the-context-window.md) — Offload bulk reads/outputs to subagents; keep summaries in the main thread.
- [never-block-on-the-human](references/principles/never-block-on-the-human.md) — Proceed on reversible work instead of asking permission; let the human course-correct.
- [encode-lessons-in-structure](references/principles/encode-lessons-in-structure.md) — Turn recurring corrections into lints, types, or runtime checks instead of more prose.
