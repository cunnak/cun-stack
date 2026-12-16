---
name: systematic-debugging
description: "Use when encountering a bug, flaky test, or unexpected behavior before proposing fixes: reproduce, trace root cause to its canonical owner, test one hypothesis, and verify the minimal fix."
---

# Systematic Debugging

Never guess-fix symptoms or stack defensive guards over broken state. Fix the first place the system went wrong at its canonical owner.

## Four-step workflow

1. **Reproduce & trace**
   - Capture the exact failure, reproduce reliably, and inspect recent diffs.
   - Trace bad values backward up the call stack until you find the original trigger rather than patching where the symptom surfaces. See [root-cause-tracing.md](root-cause-tracing.md).
2. **Identify canonical owner**
   - Compare with working paths, locate the single source of truth, and check whether duplicate owners or stale fallbacks are causing drift.
   - For flaky or timing-dependent tests, replace arbitrary `sleep` calls with explicit state polling; see [condition-based-waiting.md](condition-based-waiting.md).
   - For test pollution across suites, bisect the culprit with [find-polluter.sh](find-polluter.sh).
3. **Test one hypothesis (or PoC)**
   - Verify the root assumption with the smallest runnable PoC or failing test before committing to an architecture change.
   - If two or more fixes sharing the same premise fail, stop—challenge the premise directly rather than adding another workaround.
4. **Fix at the owner & verify**
   - Apply the smallest owner-level repair. Validate at system boundaries rather than scattering redundant checks internally; see [defense-in-depth.md](defense-in-depth.md) only when boundary/structural validation across layers is warranted.
   - Re-run the exact reproduction and end-to-end verification before claiming fixed.
