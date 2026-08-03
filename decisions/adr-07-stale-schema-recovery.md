---
status: Proposed
date: 2026-08-03
deciders: dennislwm
---

# User wants running holovault against a local database file left over from before a schema-changing app update to fail clearly, not crash with an opaque SQLite error or silently lose data

## Context and Problem Statement

`AppDatabase.schemaVersion => 1`
(`/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:26-27`),
with no `MigrationStrategy` override defined anywhere in the file. drift
only runs a migration when `schemaVersion` is bumped and a matching
`onUpgrade` step is registered
([drift's own migrations docs](https://drift.simonbinder.eu/migrations/api/)
-- `onUpgrade` is the mechanism for running `Migrator`/`customStatement`
changes between versions; nothing in holovault's code calls it today). A
schema-changing code update that ships without both a version bump and a
matching `onUpgrade` step leaves an existing on-device database file
untouched -- the next query that touches an added/renamed/dropped column
hits a raw SQLite error at the point of use, not a clear diagnosis.

`13pyholofoil` hit this exact failure mode directly, not speculatively:
`sqlite3.OperationalError: table products has no column named
last_updated`, reproduced when running against a `products.db` predating
a schema-changing ADR
(`13pyholofoil.wiki/decisions/adr-08-stale-schema-recovery.md`, Accepted).
Root cause there was `CREATE TABLE IF NOT EXISTS` being a no-op against an
existing stale table -- holovault's analog is a drift schema change
shipping without a version bump, but the resulting failure class (an
opaque low-level SQLite error instead of an actionable message) is the
same underlying risk this wiki's own ADR-01 correction already flagged as
unresolved.

## Decision Drivers

* `/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:26-27` -- `schemaVersion => 1`, no `MigrationStrategy`, confirmed live in the current code, not hypothetical.
* `13pyholofoil.wiki/decisions/adr-08-stale-schema-recovery.md` -- precedent: a directly reproduced crash from the same failure class (stale on-disk schema vs. current code expectations), resolved there via "detect and fail with a clear message, not a migration" (its Option 3), chosen over both "do nothing" and "auto-migrate."
* `decisions/adr-01-persistence-choice.md:58-66` (Corrected 2026-08-03) -- already names this exact gap as open: "holovault's own 'what happens when the local schema goes stale across an app update' decision remains open, not pre-solved by this ADR."
* [drift's migrations docs](https://drift.simonbinder.eu/migrations/api/) -- verified live: `onUpgrade` supports running arbitrary `Migrator`/`customStatement` operations, including introspection-style checks, between a declared `schemaVersion` transition.

## Considered Options

* Option 1: Do nothing -- holovault has no shipped release yet and no user data to protect; treat this as a future problem for whenever a first schema-changing update actually ships.
* Option 2: Auto-migrate -- write a real `MigrationStrategy.onUpgrade` that transforms the on-device schema to match the current code, on every version bump.
* Option 3: Detect and fail with a clear message -- on startup, compare the on-device schema's actual shape against the current code's expected shape (drift's own schema-introspection tools), and if they mismatch, surface an explicit, actionable message rather than letting the first mismatched query crash raw.

## Decision Outcome

Not decided by this proposal -- left to GATE B. Recommendation: mirrors
pyholofoil's own resolution, **Option 3**, for the same reasons pyholofoil's
ADR-08 gave -- it fixes the actual named cost (an opaque crash) without
inventing an migration path for a transition that doesn't concretely exist
yet, and it doesn't foreclose Option 2 later if a second real
schema-changing transition makes a general auto-migration mechanism worth
its cost.

### Consequences

* Good (Option 3), because the operator (today, holovault's own
  developer; later, an end user upgrading the app) gets a clear, actionable
  error instead of a raw SQLite crash.
* Good (Option 3), because it adds no new persistent-write path -- no new
  idempotency surface for GATE C to scrutinize.
* Bad (Option 3), because it still requires the developer to remember to
  write the detection check itself before it does anything -- unlike
  drift's own version-bump mechanism, this isn't automatic just from
  having a `MigrationStrategy` declared.
* Neutral, because Option 1 costs nothing now but reproduces pyholofoil's
  exact opaque-crash problem the moment holovault ships its first real
  schema-changing update -- deferring this decision doesn't remove the
  risk, only delays when it's paid.

## References

`13pyholofoil.wiki/decisions/adr-08-stale-schema-recovery.md` (Accepted, 2026-07-24);
`decisions/adr-01-persistence-choice.md` (Corrected 2026-08-03);
[drift migrations docs](https://drift.simonbinder.eu/migrations/api/).
