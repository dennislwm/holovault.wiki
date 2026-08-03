---
status: Accepted
date: 2026-07-30
deciders: dennislwm
---

# User wants imported CSV/JSON TCG collection data to persist locally between app launches and be efficiently browsable/searchable/sortable

## Context and Problem Statement

holovault imports a TCG collection's CSV/JSON data (the same source shape
`13pyholofoil` already ingests, in a different stack) and lets the user
browse it. The data needs to survive app restarts and support efficient
browsing, searching, and sorting -- re-parsing the source file from scratch
on every launch is not acceptable once the collection grows past a trivial
size. No persistence dependency exists yet in `pubspec.yaml`
(`/Users/dennislwm/fx-git-pull/16holovault/pubspec.yaml:9-16` -- only
`flutter`, `flutter_test`, `flutter_lints`); this is a greenfield decision.

## Decision Drivers

* Must survive app restarts without re-parsing the source file every launch.
* Must support efficient browse/search/sort over the collection, not just
  flat storage.
* Should be able to reuse the schema-drift and idempotency lessons already
  fought for in `13pyholofoil` (SQLite-based), per this wiki's own
  Ponytail rung 2 ("already in this developer's portfolio").
* Package must be actively maintained -- verified live via WebFetch against
  each candidate's pub.dev page this tick, not asserted from memory.

## Considered Options

* Option A: `sqflite`
* Option B: `drift`
* Option C: `Hive` / `Isar`
* Option D: `path_provider` + raw File I/O (re-parse into memory each launch)

## Decision Outcome

Chosen option: **Option B, `drift`**, because it satisfies the same
SQLite-based reuse driver as Option A while adding compile-time schema
safety and built-in migration handling that Option A leaves entirely
manual -- a closer match to the "schema drift caught loudly, never
silently accepted" lesson this project intends to carry over from
`13pyholofoil`'s own hard-won invariants. Accepted at GATE B on
2026-07-30.

Implementation detail (not a separate Considered Option -- `drift`'s own
docs already settle this with no live tension for a greenfield project):
use `drift/native` (the `dart:ffi` binding), not `drift_sqflite`. Verified
via WebFetch against [drift's platform docs](https://drift.simonbinder.eu/docs/platforms/):
"drift/native is the recommended approach for newer projects," and since
drift 2.32.0 + sqlite3 3.x, `sqlite3_flutter_libs` is no longer a required
dependency -- SQLite ships bundled automatically.

### Consequences

* Corrected 2026-08-03 (discovery defect, verified via WebFetch against
  [drift's migrations docs](https://drift.simonbinder.eu/docs/migrations/)):
  drift does NOT auto-detect or auto-migrate a stale on-device schema --
  every version transition still needs a hand-written
  `MigrationStrategy.onUpgrade` callback, the same manual-effort class as
  `13pyholofoil`'s own runtime `_check_schema()` guard (ADR-08), not a
  lower-effort replacement for it. holovault's own "what happens when the
  local schema goes stale across an app update" decision remains open,
  not pre-solved by this ADR.
* Good, because both `sqflite` and `drift` share the same underlying
  SQLite engine, so the choice between them is reversible later at
  moderate cost if `drift`'s code-generation step proves too heavy for
  this project's size.
* Bad, because `drift` requires a build-runner code-generation step
  (`build_runner`), an extra dev dependency and workflow step `sqflite`
  alone does not need.
* Neutral, because both options still require holovault to design its own
  schema from scratch -- neither carries over `13pyholofoil`'s actual
  table/column shapes, only the *pattern* of validating them.

## Pros and Cons of the Options

### Option A: `sqflite`

* Good, because it is a thin, direct SQLite binding with no
  code-generation step -- simplest path to a working schema.
* Good, because it is actively maintained: v2.4.3, published 57 days
  before this tick (verified via WebFetch against
  [pub.dev/packages/sqflite](https://pub.dev/packages/sqflite)).
* Bad, because schema validation and migrations are entirely hand-written
  -- nothing analogous to `13pyholofoil`'s `_check_schema()` guard comes
  for free.

### Option B: `drift`

* Good, because it generates type-safe Dart classes and queries from a
  declared schema, with built-in migration handling.
* Good, because it is actively maintained: v2.34.3, published 2 days
  before this tick (verified via WebFetch against
  [pub.dev/packages/drift](https://pub.dev/packages/drift)), and its own
  page states it is "stable and well tested."
* Bad, because it adds a `build_runner` code-generation step to the dev
  workflow that `sqflite` alone does not require.

### Option C: `Hive` / `Isar`

* Bad, because both are effectively unmaintained on their stable channel:
  `Hive`'s stable release is frozen at 2.2.3, published 4 years before
  this tick, with a `4.0.0-dev` prerelease that has no shipped stable
  successor (verified via WebFetch against
  [pub.dev/packages/hive](https://pub.dev/packages/hive)). `Isar`'s
  stable release is frozen at 3.1.0+1, published 3 years before this
  tick, with its own `4.0.0-dev` prerelease stalled (verified via WebFetch
  against [pub.dev/packages/isar](https://pub.dev/packages/isar)) --
  independently corroborated by
  [pub.dev/packages/isar_community](https://pub.dev/packages/isar_community),
  a fork explicitly created because "the original project['s
  maintainers]" stopped shipping stable releases.
* Bad, because neither has a SQL layer, so none of `13pyholofoil`'s
  schema-drift/idempotency lessons transfer even as a pattern -- an
  entirely different persistence model.
* Dropped from further consideration on maintenance-risk grounds alone,
  independent of feature fit.

### Option D: `path_provider` + raw File I/O

* Bad, because it directly fails this ADR's own stated requirement --
  "efficiently browsable/searchable/sortable... without re-parsing the
  source file every time it opens." Keeping only the raw file means every
  launch either re-parses it into memory or the app builds its own ad hoc
  index on top, which is reinventing what Options A/B already provide.
* Neutral, because it may still be worth keeping *alongside* whichever
  structured option is chosen, for retaining the original import file for
  re-processing or debugging -- not a competing mechanism, a complementary
  one.

## References

Checked live this tick via WebFetch, not asserted from memory:
[sqflite](https://pub.dev/packages/sqflite),
[drift](https://pub.dev/packages/drift),
[hive](https://pub.dev/packages/hive),
[isar](https://pub.dev/packages/isar),
[isar_community](https://pub.dev/packages/isar_community).

Cross-checked against `13pyholofoil.wiki`'s own decision history:
[ADR-10](../../13pyholofoil.wiki/decisions/adr-10-overrides-view-schema-sync.md)
(does not reframe onto this fork -- its problem is downstream of an
already-chosen SQLite view, not the storage-choice decision itself) and
[ADR-18](../../13pyholofoil.wiki/decisions/adr-18-explore-config-drift-detection.md)
(Rejected there for "dummy alternative"; also downstream of an
already-SQLite design, no analog to the initial storage-mechanism fork).
