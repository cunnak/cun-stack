---
name: writing-plans
description: "Use when you have aligned requirements or a design decision and need a durable, phased implementation plan (e.g., docs/plan-*.md or DSH batch handoff) before touching code. Skip for small single-owner tasks."
---

# Writing Plans

Write an implementation plan clear enough for a fresh AGY or DSH session to execute without guessing.

## When to write vs. skip

- **Write a durable plan** (`docs/plan-<topic>.md` or `PhaseN-plan.md`) when work spans 3+ files across modules, multiple batches/sessions, DSH handoffs, or touches contracts, schemas, persistence, or retirement paths.
- **Skip a separate plan file** for small, single-owner changes or bounded follow-ups under an already-locked `docs/decisions-*.md`—state a brief 4-line scope/verification summary inline and proceed.

## Plan checklist

1. **Lock inputs first**: Read `AGENTS.md` and `docs/decisions-*.md`. Never re-litigate settled choices; flag any missing decision-changing requirement with `grill` before decomposing tasks.
2. **Define scope & non-goals**: Target platform, entry points, exposed UI/API surfaces, and explicit exclusions.
3. **Map files & canonical owners**: Exact files/modules to change, shared contracts/schemas affected, and whether old paths follow `anti-entropy` (`delete-first` vs `compat-exception` vs `confirmation-first`). For UI/interaction work, carry `ui-ux-governance` criteria into affected batches.
4. **Decompose into verifiable batches**:
   - Order batches so each ends in a clean, runnable checkpoint and local `git commit` gate.
   - State each batch's exact files, expected behavior change, and real end-to-end verification command (tests, PoC, or Playwright/rendered check—not build/typecheck alone).
5. **Cross-harness execution routing** (per `~/.agents/team.md`):
   - Mark which batches run in AGY directly vs. DSH (`deepseek` for backend/general, `minimax-m4` for UI/visual blind review), and include self-contained acceptance criteria in any DSH handoff.
6. **Pre-execution sanity check**: Review once for scope coverage, zero placeholders, and real verification commands before starting Batch 1.
