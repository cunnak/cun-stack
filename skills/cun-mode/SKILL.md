---
name: cun-mode
description: "Auto-load for Cun's engineering workflow: multi-file features/refactors (3+ files or docs/decisions-*.md), AGY/DSH delegation decisions, PoC/deep debugging, UI/visual/prose quality gates, and batch verification/local git commits. Skip for simple Q&A, pure conceptual discussion, 1-2 file trivial edits, or specialized standalone tools."
---

# Cun mode

Operational workflow for Cun's working habits. Global rules in `~/.gemini/AGENTS.md` and `~/.gemini/config/GEMINI.md` remain supreme; this file adds routing and execution posture without duplicating them.

## 0. Auto-trigger scope

- **Apply automatically** when a task involves any of:
  1. Multi-file or cross-module development/refactoring (3+ files, or repo contains `docs/decisions-*.md`).
  2. Cross-harness delegation decisions between AGY and DSH (`~/.agents/team.md`).
  3. Technical branching or stubborn debugging needing a runnable PoC, `systematic-debugging`, `why`, or `blast-radius`.
  4. UI/visual/document deliverables requiring sample previews, `ui-ux-governance`, `de-slop`, `humanizer-zh`, or live E2E proof.
  5. Batch verification, local artifact validation, code retirement (`anti-entropy`), or staged local `git commit` checkpoints.
- **Skip automatically** for pure Q&A, conceptual discussion, tool comparisons, 1–2 file obvious edits, or domain-specific standalone skills (`cet-skill`, `eastmoney-quant`, `tonerelay-lightroom`).

## 1. Read-only before writes

- Inspect `git status`, `git branch -vv`, `AGENTS.md`, and `docs/decisions-*.md` before editing.
- Treat sealed `docs/decisions-*.md` and `docs/plan-*.md` as fixed contracts; never re-litigate settled choices. Record new decisions in `docs/decisions-*.md`, and capture material scope changes in `Hindsight`.
- Use parallel read-only `research` subagents (`flash`) to map legacy callers and guardrails on multi-file work.
- Run `why` (`cun-stack:why`) for commit/PR history before deleting unfamiliar logic, and `blast-radius` (`cun-stack:blast-radius`) to prove safety with runnable code.
- Apply `anti-entropy` (`cun-stack:anti-entropy`) when retiring legacy code, duplicate owners, fallbacks, or touching persistent-state/external boundaries (`delete-first` vs `compat-exception` vs `confirmation-first`).

## 2. Alignment and phase boundaries

- Separate design alignment from execution. Use concise numbered/lettered questions (`grill` / `ask_question`) to settle tradeoffs before coding; for major or high-risk architecture/product plans, optionally stress-test load-bearing assumptions with `strategy-red-team` (`cun-stack:strategy-red-team`) before locking. Automatically invoke `reframe` (`cun-stack:reframe`) when problem framing or terminology is murky, and automatically invoke `sharpen` (`cun-stack:sharpen`) when goals are clear but the prompt is shallow before running an AGY PoC or dispatching a DSH kickoff brief.
- For multi-batch or cross-session builds, write a clean execution plan with `writing-plans` (`cun-stack:writing-plans`).
- For UI, layout, or visual choices, apply `ui-ux-governance` (`cun-stack:ui-ux-governance`) and provide concrete previews or sample renderings alongside descriptions; never force selection from abstract text alone.
- Constrain scope explicitly (target platform, entry points, exposed controls) instead of adding broad fallbacks or cluttered controls.
- Settle uncertain technical forks with a small runnable PoC before locking them into a plan.
- When closing a planning or alignment session, output a self-contained kickoff prompt for a clean execution session when requested.

## 3. AGY / DSH delegation and quota routing

- Read `~/.agents/team.md` before delegating across AGY and DSH.
- Keep planning, architecture review, and final acceptance in AGY; delegate multi-file coding and frontend passes to DSH per `team.md`, checking that the assigned model matches the role (`deepseek` for general/backend, `minimax-m4` for UI/visual blind review).
- Keep small changes (1–3 files, under ~5 rounds) in AGY directly to avoid cross-harness coordination and cold-start overhead.
- Require independent AGY code review and live verification on every DSH delivery; reject incomplete batches. Include any DSH-side acceptance constraints explicitly in the kickoff brief, since DSH does not auto-read this file.
- When handling review feedback or pushback, apply `receiving-code-review` (`cun-stack:receiving-code-review`) to verify against codebase reality before editing.

## 4. Verification, debugging, and anti-slop

- For bugs, flaky tests, or recurring failures, apply `systematic-debugging` (`cun-stack:systematic-debugging`) to trace root cause to its canonical owner before editing.
- Never claim completion from builds, typechecks, or static inspection alone. Prove behavior with executed E2E/Playwright loops, PoC scripts, or rendered artifact checks.
- Verify deliverables in their real runtime or final deliverable form (e.g., packaged app, rendered output, or running entry point), not only repo source files; check `<repo>/.agents/skills/verify-*/` first when present, and use `create-verification-skill` / `maintain-verification-skill` for long-lived stateful projects.
- Use `interrogate` (`cun-stack:interrogate`) to stress-test contested diffs (keeping only run-proven findings), or `arena` (`cun-stack:arena`) when comparing multiple implementation approaches.
- Strip AI-flavored boilerplate, redundant annotations, and cluttered controls from UIs and prose (`de-slop`, `humanizer-zh`); prefer progressive disclosure and collapsible hierarchy over flat button walls.

## 5. Process and rule hygiene

- Deliver in small verifiable batches. After each batch, report changes and proof, then stop for user confirmation before running local `git commit` (never `git push` unless explicitly requested).
- When a mistake repeats or a habit is corrected, fix the code and propose encoding the rule into lints, tests, or the owning config (`~/.agents/team.md`, `AGENTS.md`, or `correct` / `reflect` / `no-prose`) instead of adding redundant prose.

## 6. Reply style

- Lead directly with the answer, options with tradeoffs, or concrete state; omit openers, filler, and restatements.
- Match terse user steering (`@[Quote]`, single-letter picks, `"继续"`) without ceremony.
- Close every turn with the two required check questions and the list of skills used.
