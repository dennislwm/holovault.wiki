---
status: Accepted
date: 2026-07-30
deciders: dennislwm
---

# User wants to add and edit override fields on a collection item without altering the app's compile-time schema, and see those overrides merged transparently with the original imported data

## Context and Problem Statement

`CollectionItems` (`/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:10-35`)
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
* **pyholofoil's config is a three-file split, not one file**, verified
  directly against `13pyholofoil/app/transform.py:61-107,163-260` and the
  three YAML files themselves: `datasette.local.yaml` is the only
  human-edited file (declares `x-overrides-extra-columns` per table,
  `x-overrides-tables`, `x-overrides-defaults` -- intent only, no queries);
  `datasette.generated.yaml` is 100% machine-written by
  `_generate_overrides_queries()` (`transform.py:163-220`, header states
  "do not hand-edit") and holds the mechanical `copy-to-overrides`/
  `backfill-null-extra-columns` SQL derived from the declared columns;
  `datasette.yaml` is the merged output of the two
  (`_merge_datasette_config()`, `transform.py:241-260`, base=generated,
  overlay=local) -- the file Datasette actually loads at runtime. This
  splits the "developer-declared config" driver above into two distinct
  sub-questions Option 2 and Option 3 answer differently: (a) does
  holovault need this generate+merge split at all, or does one file
  suffice, and (b) what re-runs the generate step, and how reliably.
* **Override persistence across re-import depends on the join key, not on
  which option is chosen.** Verified against pyholofoil's own guarantee
  (`transform.py:110-160`, `_ensure_overrides`): the overrides table is
  `CREATE TABLE IF NOT EXISTS` (never dropped/recreated) and import
  "never writes to this table" (line 113-114) -- overrides survive every
  re-import because the merged view re-joins live on each read. holovault
  must reproduce both properties for either option to inherit this
  guarantee: `ensureOverridesSchema()` (Option 2) or the generated table's
  migration (Option 3) must use `IF NOT EXISTS`, and `upsertItem`
  (`database.dart:82-87`) must keep touching only `CollectionItems`. This
  is a shared requirement, not a distinguishing factor between the two
  options.
* **holovault-specific join-key risk, absent from pyholofoil.**
  `deleteMissingImportedIds` (`database.dart:97-101`, ADR-10) deletes a
  `CollectionItems` row outright, including its autoincrement `id`, when
  an item drops out of an import. pyholofoil's `products` table has no
  equivalent delete-on-missing behavior, so this failure mode is new to
  holovault: if the overrides table keys on `CollectionItems.id` rather
  than `importedId`, an item that temporarily disappears from an import
  and later reappears gets a NEW `id` on re-insert, orphaning its old
  override row -- the user's override silently vanishes. The overrides
  table must key on `importedId` (the stable text key), not the
  autoincrement `id`, for either option.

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

Chosen option: **Option 3**, over Option 2, on genuine tradeoffs (Option 1
alone is still hard-ruled-out, per Decision Drivers). Option 2 is a real,
working alternative -- not a dummy -- and offers a real advantage Option 3
lacks: no second code-generation tool to build and maintain, and no
config/schema staleness risk (see Option 2's Good consequences below).
Option 3 wins anyway because:

* Full compile-time type safety on override columns -- a typed Dart field
  (`overrides.isFavorite` as a real `bool?`), not `Map`/dynamic row access
  with manual casting. A renamed or mistyped column fails the build, not
  silently at runtime.
* Native drift `.watch()` reactivity on the merged view -- UI screens
  (ADR-04) get live updates for free via `db.select(db.mergedItemsView).watch()`,
  instead of a hand-rolled polling/invalidation `Stream` wrapper Option 2
  would require.
* The persistence and join-key guarantees established in Decision Drivers
  above (`IF NOT EXISTS`, keying on `importedId`) apply identically to
  Option 3's generated table -- switching options does not weaken them.

This is a real, accepted tradeoff, not a free win -- Option 3's staleness
risk (generated Dart source only reflects the config as of the last
regeneration; a forgotten `build_runner` re-run leaves schema and config
silently out of sync, with no runtime signal, unlike pyholofoil's
always-read-fresh `datasette.yaml`) is real and must be mitigated
operationally: the pre-build codegen step should run as part of the same
command that invokes `build_runner`, never as a separate manual step a
developer can forget.

### Consequences

* Good, because override columns get full compile-time type safety --
  typed Dart fields via the generated `CollectionItemOverrides` table,
  not raw SQL `Map` access.
* Good, because the merged view is a real drift `View` class, giving
  native `.watch()` reactivity to ADR-04's UI screens with no manual
  `Stream` wrapper.
* Good, because it still reproduces pyholofoil's proven three-part shape
  (base table / overrides table / merged view) and its persistence
  guarantee (`IF NOT EXISTS`, import never writes to the overrides table).
* Bad, because it requires building and maintaining a *second*
  code-generation tool (config -> Dart source, on top of drift's own
  `build_runner`) -- real ongoing tooling complexity, not a one-time cost.
* Bad, because the generated Dart source must be re-generated and the app
  rebuilt every time the config changes, or the schema and config
  silently drift apart with no runtime signal -- unlike pyholofoil, whose
  `datasette.yaml` is read fresh on every process run and structurally
  cannot fall out of sync this way. Mitigation: wire the codegen step into
  the same command as `build_runner` so it can't be run alone and
  forgotten.
* Good (Option 2, rejected), because it mirrors pyholofoil's actual
  mechanism directly -- config parsed fresh at every app start, no
  staleness risk, no second toolchain.
* Bad (Option 2, rejected), because override columns stay outside drift's
  type-safe row classes (raw `Map` access, manual casting for non-text
  types) and the merged view isn't reachable through `.watch()` without a
  hand-rolled `Stream` wrapper -- both gaps Option 3 closes.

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

Local: `/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:10-35`
(only `CollectionItems` exists today -- no overrides table or merged view yet, not an extension of
existing work).
