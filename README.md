# Cun Stack

An Antigravity plugin bundling 19 curated engineering workflow skills: phase-gated alignment, cross-harness routing (AGY / DSH), runnable verification, root-cause debugging, UI/UX governance, and anti-bloat hygiene.

## Included Skills (19)

### Workflow & Planning
- `cun-mode` — End-to-end engineering posture: read-only scouting, phase boundaries, AGY/DSH delegation, real-runtime verification, and staged commits.
- `writing-plans` — Durable, batch-verifiable implementation plans (`docs/plan-*.md` or DSH handoffs) with explicit file ownership and verification commands.
- `anti-entropy` — Three-tier retirement rule (`delete-first`, `compat-exception`, `confirmation-first`) when removing legacy paths, duplicate owners, or fallbacks.
- `ui-ux-governance` — User-effort-first UI/interaction rules and boundary checklist, paired with real browser/rendered checks.

### Alignment, Framing & Red-Teaming
- `in-your-own-words` — Restate goals and the underlying problem before acting.
- `reframe` — Borrow precise terminology from neighboring fields and rewrite problem framing.
- `sharpen` — Upgrade a clear-goal prompt to expert depth (first-hand sources, tools, external checks) for AGY PoC or DSH kickoff briefs.
- `strategy-red-team` — Steelman and attack load-bearing assumptions in a PRD, roadmap, or strategy; rank failure modes and kill criteria.
- `arena` — Spawn parallel heterogeneous candidates against a shared rubric, pick a base, graft winners' strengths, and verify.

### Debugging, Review & Verification
- `systematic-debugging` — Four-step root-cause tracing to the canonical owner, plus references for condition-based waiting, defense-in-depth, and test-polluter bisection.
- `blast-radius` — Find non-obvious downstream breakage and prove the core safety fact by running real code.
- `interrogate` — Multi-model adversarial review where only findings proven by an executed command or repro survive.
- `receiving-code-review` — Technical verification and pushback rules when processing review feedback without performative agreement.
- `why` — Answer design rationale, regressions, and thresholds from commit/PR history rather than guessing from code.
- `create-verification-skill` — Generate a project-local `.agents/skills/verify-<app>/` E2E verification skill and feature map for long-lived repos.
- `maintain-verification-skill` — Keep a project-local verification skill and feature map aligned via parallel source checks and a live pass.

### Rule & Prose Hygiene
- `correct` — Encode recurring agent mistakes into architecture, types, lints, or tests rather than repeating prose reminders.
- `no-prose` — Audit agent-facing prose, enforce rules in code/checks, and prune surviving text via blinded ablation.
- `reflect` — Mine active session transcripts for durable learnings routed to concrete skill edits.

## Installation

### Antigravity (Plugin)

Clone directly into your Antigravity plugins directory:

```bash
git clone https://github.com/cunnak/cun-stack.git ~/.gemini/config/plugins/cun-stack
```

On Windows PowerShell:

```powershell
git clone https://github.com/cunnak/cun-stack.git "$env:USERPROFILE\.gemini\config\plugins\cun-stack"
```

Or download `cun-stack-v1.1.0.zip` from [Releases](https://github.com/cunnak/cun-stack/releases) and extract it to `~/.gemini/config/plugins/cun-stack/`.

## License

MIT
