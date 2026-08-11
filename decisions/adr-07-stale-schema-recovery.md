---
status: Accepted
date: 2026-08-11
deciders: dennislwm
---

# User wants running holovault against a local database file from an unrecognized or mismatched schema to fail clearly, not crash with an opaque SQLite error or silently lose data

## Context and Problem Statement

`AppDatabase` (`/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:50`)
now declares `schemaVersion => 3` with an `onUpgrade` `MigrationStrategy`
covering the two known transitions (`from < 2`, `from < 3`). This ADR was
originally deferred while `schemaVersion` was still `1` and no schema
change had ever shipped -- the trigger was "the first schema-changing
update." That has since happened twice (REQ-006 to v2, REQ-016 to v3),
without this deferred item ever being revisited. The remaining open
question the original deferral named is still live: `onUpgrade` only
handles the two branches it names explicitly. A database file at some
future unexpected version (corrupted, hand-edited, or from a rolled-back
app version newer than the running binary) falls through both branches
silently -- no migration runs, no error is raised, and the app proceeds
against a schema that may not match its own generated queries.

## Decision Drivers

* LOCAL (`/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:50-89`):
  current `MigrationStrategy.onUpgrade` handles only `from < 2` and
  `from < 3` -- no `else`/fallback branch exists for any other `from`
  value.
* LOCAL: `CollectionItems` is no longer a "proof-of-concept" placeholder
  (the comment cited by the original deferral) -- it now carries 24 real
  columns (ADR-09) plus a joined override table (ADR-03), so a
  schema-mismatch failure now has real user data at stake, not a stub.
* EVIDENCE (`../13pyholofoil.wiki/decisions/adr-08-stale-schema-recovery.md`,
  verified at GATE A): `status: Accepted` (2026-07-24), Decision Outcome
  "Option 3: detect and fail with a clear message" -- confirms real
  precedent for a detect-and-fail approach, though pyholofoil's own
  mechanism (`PRAGMA table_info`, renaming to `products_stale_<timestamp>`)
  is SQLite-specific and not reused directly; Option 3 below reframes the
  strategy to drift's own API surface instead.

## Considered Options

* Option 1: do nothing -- leave `onUpgrade` as-is. An unrecognized `from`
  silently no-ops; queries against missing/changed columns may throw an
  unrelated, confusing SQLite error deep in app code.
* Option 2: auto-migrate defensively -- attempt a best-effort schema
  reconciliation (e.g. recreate tables) for any unrecognized `from`.
  Risks silently discarding user data with no warning.
* Option 3: detect-and-fail -- add an `else` branch (or a
  `beforeOpen`/version check) that throws a named, catchable exception for
  any `from` not explicitly handled, so the app can surface a clear
  "unsupported database version" message instead of an opaque crash or
  silent corruption.

## Decision Outcome

**Accepted at GATE B: Option 3, detect-and-fail.** Add a fallback branch
to `MigrationStrategy.onUpgrade` for any `from` not explicitly handled,
throwing a named, catchable exception instead of silently no-op'ing or
attempting an unverified best-effort migration.

### Consequences

* Good (Option 3), because it turns an undiagnosable crash into a named,
  catchable failure mode with no risk of silent data loss.
* Bad (Option 3), because it requires a UI path (an error screen or
  SnackBar) to actually surface the exception to the user -- scope for the
  REQ this ADR would file, not this ADR itself.
* Bad (Option 1), because it leaves the exact problem this ADR exists to
  address unaddressed.
* Bad (Option 2), because "best-effort" migration for an unknown schema
  shape cannot be verified safe -- it risks exactly the silent data loss
  this ADR is meant to prevent.

## References

`/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart`;
originally deferred in this wiki's `Deferred.md` (removed on promotion,
2026-08-11) -- see that entry's git history for the original deferral
rationale.
