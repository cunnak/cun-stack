---
name: create-verification-skill
description: "Generate a project-local verification skill (.agents/skills/verify-<app>/) that drives your app like a user — any language, framework, or platform. Use for /create-verification-skill, 'make a control skill for this repo', or when a long-lived repo lacks scripted E2E proof."
disable-model-invocation: true
---

# Create a verification skill

Every long-lived project needs a scripted way to drive the real app and prove end-to-end behavior: launch it, exercise a feature the way a user would, and capture surviving evidence. This skill generates a project-local skill at `<repo>/.agents/skills/verify-<app>/` (shared by AGY and DSH; use `.cursor/skills/` or `.claude/skills/` only if the repo already standardizes there). Write for a cold agent mid-task that has never seen the app.

## 1. Interview the repo, not the user

Answer from the codebase first; ask the user only what cannot be observed:

- **Surface:** web UI, CLI/TUI, desktop app, API, mobile app, or library. Pick the primary surface and note the rest.
- **Run:** exact local dev/start command (package scripts, Makefile, README), ports, env vars, migrations, seed data, and auth.
- **Drive:** existing harnesses first (Playwright specs, PTY helpers, curl endpoints, debug ports); otherwise choose browser/Playwright/AGY `browser` subagent for web/Electron, PTY/CLI runner for terminal apps, or HTTP for services.
- **Observe:** screenshots, DOM/ARIA snapshots, terminal transcripts, response bodies, logs, exit codes, and persisted file/DB state.
- **Isolate:** check whether two instances can run side by side (ports, temp data dirs, profiles). Never double-drive a shared live user session.

If the checkout does not build or start as-is, fix or report that precisely before generating; do not write a verification skill against a broken base.

## 2. Generate the skill

Write `<repo>/.agents/skills/verify-<app>/SKILL.md` with YAML frontmatter (`name: verify-<app>` and a `description` naming the app, surface, and trigger) plus these grounded sections (no placeholders):

- **Launch:** exact command to start from an empty/isolated data dir (including migrations and seed data) and how to confirm it is truly usable (not merely that a port opened). Include teardown. For short-lived CLIs, launch means build once and run each drive in an isolated process/working dir.
- **Doctor:** one read-only check proving the instance is healthy and ours (process alive, expected build/version, port/URL owned by this run, auth valid). Run this first whenever anything looks off.
- **Drive:** exact commands and stable handles from this repo (ARIA roles/names, data attributes, CLI flags, routes) rather than fragile coordinates or tab order.
- **Evidence:** what to capture and where it is stored. Enforce real-path proof: exercise the full loop (`user action -> real backend/persisted state change -> rendered echo`), capture a second read-only view of persisted state, forbid mocks that replace the system under test (`prove-it` standard), and verify what any dry-run/test mode actually skips by observing files/network/git refs.
- **Cleanup:** how to tear down instances started by the run. Record spawned PIDs (e.g. `Start-Process -PassThru` on Windows/PowerShell or explicit PID tracking on POSIX) and kill only what you started—never kill by image/process name (`node.exe`, `python.exe`). Remove scratch state, **never the evidence**; proof artifacts must survive teardown at the named path.
- **Helpers:** any bundled helper script must be runnable as-is with exact invocation documented in `SKILL.md`.
- **Upkeep:** 3-line reminder to update `features/` and re-run `Doctor` whenever user-facing routes, selectors, or startup contracts change, or run `maintain-verification-skill`.

## 3. Seed the feature map

Create `<repo>/.agents/skills/verify-<app>/features/README.md` plus one file per top user-facing feature (3–5 to start, from routes, commands, menus, or docs), following [`references/feature-map-example/`](references/feature-map-example/). Each feature file uses four H2 sections in order: `Sub-features`, `How to get to it (user POV)`, `Driving it with <harness>`, and `Gotchas`. Missing seed preconditions must fail loudly and be recorded in `Gotchas`—never weaken a journey to make it pass.

## 4. Prove the generated skill before handing it over

Execute its own instructions end to end once: `Launch` -> `Doctor` -> drive ONE mapped feature -> capture evidence -> `Cleanup` -> confirm the proof artifact still exists at the named path. Run `Cleanup` after failed attempts too so broken runs never strand processes or ports. Report any stand-in setup steps not yet tested on the real target.
