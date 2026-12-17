---
name: maintain-verification-skill
description: "Periodic audit that keeps a project's verification skill (.agents/skills/verify-*/) and feature map honest: parallel source checks per feature, one live pass driving every feature, and verified map/harness fixes. Use for /maintain-verification-skill or 'audit the verify skill'."
disable-model-invocation: true
---

# Maintain a verification skill

A feature map rots as the app evolves. Keep the unit of rigor at the feature level: check every feature file against source and exercise every feature live.

## Outcomes

Pick one and report it explicitly:

- **clean** — every feature received source and live coverage; no drift or harness gaps found.
- **changed** — proven doc, harness, or feature-map fixes applied and verified (present diff + proof and wait for confirmation before local `git commit`; open a PR only if requested).
- **blocked** — coverage could not finish or a fix could not be verified safely; state the exact blocker.

## Edit scope

Edit only the verification skill's own directory (`SKILL.md`, `features/`, and its helper scripts). Never edit product code during a maintenance run: broken app behavior is a product regression to report, not doc drift to paper over.

## Pass

0. **Locate the target.** Find `verify-*/` under `<repo>/.agents/skills/` first (then `.cursor/skills/`, `.claude/skills/`, `.pi/skills/`). If multiple exist, ask which one; if none exist, stop and point to `create-verification-skill`.
1. **Index hygiene.** Reconcile `features/README.md` against sibling files in `features/` (missing, extra, duplicate, or dead entries).
2. **Source wave.** Launch concurrent read-only `research` subagents (one per feature file) to verify entry points, flag likely doc drift with file/line citations, and return one concise live-verification recipe. Subagents must never edit files or drive the app.
3. **Reconcile.** Merge overlapping recipes into minimal app states, spot-check cited drift, and scan recent git changes for new user-facing surfaces missing from `features/`.
4. **Live pass.** The coordinator owns all driving, following the verification skill's `Launch` model while holding three invariants:
   - Always run `Doctor` before the first drive, on every fresh session, and after any failed drive (relaunch/reset if UI state wedged on a healthy process).
   - Confirm captured proof artifacts survive every `Cleanup` at their named path.
   - Clean failed-iteration residue via tracked PIDs (never kill by process image name on Windows/POSIX).
   - A feature blocked by a concrete missing prerequisite (auth, OS, external service) is marked `verified-unreachable` with the attempted route and unmet prerequisite; if the map omitted that prerequisite, fix the map as drift.
5. **Triage.** Wrong user-POV steps -> doc drift (fix map). Working app behavior the harness fails to drive -> harness gap (fix and re-drive live). Broken app behavior -> product regression (report to user without hiding it).
6. **Report and checkpoint.** Re-read changed files, summarize feature coverage and outcomes cleanly, keep scratch run notes out of git, and stop for confirmation before any local `git commit`.
