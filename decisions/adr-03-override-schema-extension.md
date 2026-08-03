---
status: Proposed
date: 2026-07-30
deciders: dennislwm
---

# User wants to add and edit override fields on a collection item without altering the app's compile-time schema, and see those overrides merged transparently with the original imported data

**Held:** waiting on a minimal-viable import slice first (CSV/JSON file ->
parsed rows -> `upsertItem()`; unbuilt -- today the only path into
`CollectionItems` is a direct `upsertItem()` call from a test). Overrides
have nothing real to attach to without imported data; import is the actual
MVP gap, overrides are a layer on top. Right decision shape either way
(Option 2 vs Option 3 both real candidates), just not yet the right
moment. (Previous Held reason -- ADR-04's GATE B decision -- resolved
without the awaited signal: ADR-04 shipped against ADR-01's base table
only, never exercising Option 2's raw-SQL view; see this ADR's 2026-08-03
GATE A Pass findings.)

## Context and Problem Statement

`CollectionItems` (`/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:11-16`)
is the only table today -- no overrides table, no merged read layer, no
UI. holovault is meant to follow the same three-part pattern
`13pyholofoil` already uses (base table / overrides table / merged view),
but `drift`'s generated schema is fixed at compile time, unlike
pyholofoil's raw `sqlite3` access -- this ADR decides the concrete
mechanism for the two pieces that don't yet exist: additive schema
extension, and the merged read layer.

## Decision Drivers

* Mirrors pyholofoil's proven three-part shape directly (verified against
  `13pyholofoil/app/transform.py:39,95-131,116` this session): base table
  idempotent upsert with schema-drift checking, an overrides table that
  gains config-declared columns additively (never dropping one, per
  pyholofoil's own Rejected ADR-23 audit-trail rationale), a merged view
  recreated on each change.
* `drift`'s compile-time schema tools (`Migrator.addColumn`, the `View`
  class) both require columns to be known at codegen time -- verified via
  WebFetch against drift's own migrations and views docs. This rules out
  using them directly against a config file parsed as data at app
  runtime (Option 2's model) -- but not against a config consumed by an
  earlier code-generation step that emits Dart declarations before
  drift's own codegen runs (Option 3's model); "developer-declared"
  (who/when authored the config) and "known to drift's codegen" (whether
  it reaches drift as Dart source or as a runtime-parsed data file) are
  different axes, and conflating them was an earlier oversight in this
  ADR's own reasoning, corrected here.
* **Where the column names actually come from, verified directly against
  pyholofoil's own mechanism** (`app/transform.py:60-79`,
  `_load_extra_override_columns()`): pyholofoil's extra columns are read
  from `datasette.yaml`'s `x-overrides-extra-columns` key, a file checked
  into the repo and hand-edited by the operator/developer ahead of any
  pipeline run -- not derived from a live UI action or invented at
  runtime. `Makefile:66-67`'s `build` target itself only reads FROM the
  already-built `products_merged` (`--source-table`); the config load
  happens earlier, during `transform`. holovault's direct analog is a
  **developer-declared config asset bundled into the app at `flutter
  build` time** (e.g. a YAML/JSON file under `assets/`, compiled into the
  app bundle, read at startup) -- not an end-user "add field" UI action.
  This resolves what would otherwise be a real platform mismatch: mobile
  apps have no natural equivalent of "the operator edits a bundled config
  file mid-run" the way a CLI repo does, but a build-time-bundled asset,
  edited only by the developer before shipping, has no such mismatch --
  it is durable and versioned exactly like `datasette.yaml` is.
* Must not break `upsertItem`'s existing idempotency (ADR-01) -- whatever
  mechanism is chosen for overrides is additive to that, not a
  replacement.

## Considered Options

* Option 1: `Migrator.addColumn` for schema extension, drift `View` class
  for the merged layer -- drift's own built-in, type-safe mechanisms.
* Option 2: `customStatement('ALTER TABLE ... ADD COLUMN ...')` for schema
  extension, `customStatement('CREATE VIEW ...')` rebuilt on each schema
  change for the merged layer -- raw SQL, mirrors pyholofoil's own
  mechanism directly, config parsed as data at app runtime (same moment
  pyholofoil's own `datasette.yaml` is parsed by its running process).
* Option 3: a custom pre-build code-generation step reads the developer's
  config and writes actual Dart column declarations into the schema
  source, before drift's own `build_runner` codegen runs -- this makes
  the columns genuinely compile-time-known by the time drift processes
  them, so `Migrator.addColumn` and the `View` class (Option 1's own
  mechanisms) become usable after all, just gated behind an extra
  generation step the config-vs-runtime distinction in Decision Drivers
  doesn't rule out on its own.

## Decision Outcome

Chosen option: **Option 2**, over Option 3, on genuine tradeoffs rather
than a hard constraint this time (Option 1 alone is still hard-ruled-out,
per Decision Drivers). Option 3 is a real, working alternative -- not a
dummy -- and offers real advantages Option 2 lacks: full type safety on
override columns, and native reactive `.watch()` support on the merged
view (resolving the exact Bad consequence Option 2 carries below).
Option 2 wins anyway because:

* Option 3 requires building and maintaining a *second* code-generation
  tool (config -> Dart source, on top of drift's own `build_runner`) --
  real ongoing tooling complexity, not a one-time cost.
* Option 3's generated Dart source must be re-generated and the app
  rebuilt every time the config changes, or the schema and config
  silently drift apart with no runtime signal -- a failure mode pyholofoil
  cannot have at all (`datasette.yaml` is read fresh on every process
  run, so it's structurally impossible for pyholofoil's config and
  runtime state to fall out of sync the way a stale codegen artifact
  could here).
* Option 2 mirrors pyholofoil's actual mechanism directly, config parsed
  fresh at every app start -- Option 3 only mirrors pyholofoil's outcome
  (a working overrides system), not its live-read property.

This is a real, revisitable tradeoff, not a closed question -- if
override columns turn out to change often enough that Option 2's
non-type-safe access becomes a real pain point, or if the
`.watch()`-reactivity gap (see Consequences) proves costly to work
around in ADR-04's implementation, Option 3 is a legitimate future
reconsideration, not a rejected dead end.

### Consequences

* Good, because it mirrors pyholofoil's own already-working mechanism
  directly, at the SQL-statement level, not just conceptually.
* Good, because `customStatement`'s raw SQL gives `PRAGMA table_info`-style
  introspection the same way pyholofoil's `_ensure_overrides()` uses it to
  check for existing columns before adding one, avoiding a duplicate
  `ALTER TABLE` on an already-present column.
* Bad, because any column added this way falls outside drift's generated
  type-safe row classes -- reading/writing an override-only column means
  raw SQL result-set access (a `Map`/dynamic row), not a generated
  `CollectionItemOverridesData` field, for every such column.
* Bad, because the merged view, being a `customStatement`-created SQL
  view rather than a `drift` `View` class, is not directly reachable
  through drift's reactive `.watch()` streams the same way a generated
  table/view is -- the UI-facing implementation (ADR-04) needs to account
  for this when wiring reactivity, likely by wrapping a raw query in a
  `Stream` manually rather than getting one for free.
* Good (Option 3, rejected), because it would give full type safety on
  override columns and native `.watch()` reactivity on the merged view --
  both of Option 2's Bad consequences above go away under this option.
* Bad (Option 3, rejected), because it requires building and maintaining
  a second code-generation tool, and creates a real staleness risk: the
  generated Dart source only reflects the config as of the last time it
  was regenerated, with no structural guarantee (unlike pyholofoil's
  always-read-fresh model) that config and schema stay in sync between
  regenerations.

## References

Verified via WebFetch against drift's own docs:
[Migrations API](https://drift.simonbinder.eu/migrations/api/)
("`Migrator.addColumn(schema.table, schema.table.column)` exists but
requires the column to be declared in the compile-time schema") and
[Views](https://drift.simonbinder.eu/dart_api/views/) ("drift's `View`
class is a compile-time construct... no support found for runtime
`CREATE VIEW` with dynamic columns").

Read directly: `13pyholofoil/Makefile:66-67` (`build` target only reads
`--source-table products_merged`, does not itself load extra-column
config) and `13pyholofoil/app/transform.py:60-79`
(`_load_extra_override_columns()`, reading `datasette.yaml`'s
`x-overrides-extra-columns` key, checked into the repo ahead of any
pipeline run).

Local: `/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:11-16`
(only `CollectionItems` exists today -- fresh fork, not an extension of
existing work).
