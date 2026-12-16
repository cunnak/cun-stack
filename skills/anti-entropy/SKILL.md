---
name: anti-entropy
description: "Use when retiring old logic, collapsing duplicate owners, removing fallbacks, or touching schema/persistence/source-of-truth boundaries; three-tier decision rule (delete-first, compat-exception, confirmation-first)."
---

# Anti-Entropy

Reduce internal complexity safely when retiring legacy paths, duplicate owners, or stale fallbacks.

## Three-tier decision rule

Classify the target before editing:

1. **Internal code retirement (`delete-first`)**
   - Unused internal helpers, duplicate owners, stale fallback branches, compat-only wrappers, and dead tests/config tied to removed internal behavior.
   - Migrate remaining internal callers and delete the old path in one wave; unknown internal callers do not justify keeping dead layers.
2. **External compatibility boundary (`compat-exception` or confirm)**
   - Public APIs, CLI/config formats, schemas, or persisted read paths with active external consumers: keep a narrow compatibility layer only when proven needed, or document the breaking boundary and confirm before removing.
3. **Persistent or irreversible state (`confirmation-first`)**
   - Live databases (`DROP TABLE`/`DROP COLUMN`/`TRUNCATE`), user/source-of-truth files, billing/audit/permission records, or non-rebuildable queues.
   - Never delete automatically or treat generic `"OK"`/`"continue"` as authorization. Stop, disclose exact targets and rollback notes, and require explicit scoped confirmation before running destructive operations.

## Before deleting

1. Name the obsolete responsibility vs. any legitimate capability still carried by the target (remove only the obsolete responsibility if the carrier still owns valid work).
2. Run `why` on unfamiliar legacy guards before assuming they are dead, and run `blast-radius` when shared contracts or persistence seams are involved.
3. Verify both the preserved behavior and that the retired path is no longer reachable.
