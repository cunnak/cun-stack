---
name: sharpen
description: "Auto-trigger before dispatching a non-trivial task to DSH (dsh-collab) or starting an AGY PoC/implementation when goals are clear but the user prompt is short, shallow, or lacks first-hand sources, methods, and external verification criteria. Skip for casual Q&A, 1-2 file obvious edits, or tasks with an existing spec or docs/plan-*.md. Also supports /sharpen."
---

Make the current task deeper, not bigger. If goals, constraints, or tradeoffs are still undecided, stop and suggest `grill` (or `reframe` if problem framing is unclear) first.

Before rewriting the prompt, answer four things:

1. Say what a top professional in this field would do here that the user didn't ask for.
2. Name the rawest material they would start from instead of digested summaries.
3. Name the specific methods and tools they would use.
4. Say what external signal—other than you or the user—would prove the result is right.

Then rewrite the prompt to ask for exactly that:

- If the rewritten prompt targets **AGY**, ask it to run a small runnable PoC for any choice an experiment can settle and recommend an option from observed output.
- If it targets **DSH** (`dsh-collab`), keep exploratory PoCs in AGY first and format the rewritten prompt as a self-contained kickoff brief (context, absolute paths, off-limits boundaries, and external acceptance criteria—referencing `.agents/skills/verify-*/` if present).
- Leave product or preference choices that no experiment can settle for the user to decide.
- When auto-triggered on a thin prompt (rather than explicit `/sharpen`), keep the 4-point upgrade concise and confirm the sharpened brief/PoC plan with the user before dispatching or editing.
