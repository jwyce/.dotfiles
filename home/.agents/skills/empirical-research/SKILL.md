---
name: empirical-research
description: "Research new asks, feature ideas, or technical proposals against the project's design principles, project goals, and skills — and verify key assumptions empirically. Use for /empirical-research, evaluating a new idea or ask, feasibility spikes, or checking whether a proposal holds up in reality."
---

# Empirical Research

Evaluate a new ask, feature idea, or technical proposal against the project's **design principles**, **project goals**, **relevant skills**, and **empirical reality** — so decisions rest on observed evidence rather than vibes or speculation.

## Process

### 1. Ground in project context
Before analyzing the ask, read:
- The project's design principles (e.g., `.agents/design-principles.md` or `docs/design-principles.md`)
- The project's goals and subsystem metrics (e.g., `.agents/project-goals.md` or `docs/project-goals.md`)
- Any relevant project-local or global skills and the actual code paths the ask touches

If principles or goals don't exist yet, note that briefly and evaluate against the codebase's observable conventions instead.

### 2. Decompose into hypotheses
Translate the ask into:
- **Goal alignment:** Which overall or subsystem goals does this advance? Which guardrails could it hurt?
- **Principle alignment:** Which design principles support or conflict with it?
- **Riskiest assumptions:** The 1–3 concrete claims that *must* be true for this idea to work (e.g., performance headroom, API capability, data shape, dependency behavior, user workflow fit).

### 3. Check empirically
Do not settle testable questions with prose. For each risky assumption, run the smallest real check that produces direct evidence:
- **Codebase reality:** Trace actual call sites, schemas, and constraints (don't assume from filenames).
- **Measurements & spikes:** Run a targeted benchmark, throwaway prototype, curl/CLI probe, or repro script against real inputs. Clean up throwaway files when done unless asked to keep them.
- **External facts:** Verify library APIs, limits, or platform behavior against primary docs or by running the real tool/version installed.

Record exact commands, inputs, and observed numbers. Clearly separate **observed facts** from **inferences**.

### 4. Deliver a decision-ready verdict
Keep the report tight and actionable:
- **Verdict:** `Go` | `Go with constraints` | `No-go` | `Needs human call`
  - Use `Needs human call` only when the ask exposes a genuine value judgment not yet covered by `design-principles` or `project-goals` — and propose the exact principle or goal update that would resolve it next time.
- **Principles & Goals Check:** Cite specific principles and subsystem goals (pass / tension / conflict).
- **Empirical Findings:** What you actually tested, how, and what happened.
- **Recommendation & Smallest Next Step:** Concrete scope, tradeoffs, and the cheapest verifiable first slice (or why to drop it).
