---
status: Proposed
date: 2026-08-04
deciders: dennislwm
---

# User wants an imported collection record's real fields (pricing, grading, set/product identity, catalog-lookup IDs) to actually persist, not be silently reduced to a three-column placeholder

## Context and Problem Statement

`CollectionItems` (`/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:11-16`)
declares exactly three columns: `importedId`, `name`, nullable `extra` --
an explicitly-labeled proof-of-concept schema (per its own comment,
`database.dart:7-10`), never derived from a real TCG collection export.

A real export has far more shape than this. `../13pyholofoil`'s actual
`ShinyExport-20260802.csv` header line is `id,product_name,set_name,
brand_name,discriminator,rarity,quantity,value_total,value_per_unit,
value_currency,paid_total,paid_per_unit,paid_currency,grade_type,
grade_subtype,group_name,group_wishlist,tcgplayer_id,pricecharting_id,
doubleholo_id,date_added,tag` -- 22 real columns, none named `importedId`,
`name`, or `extra`. This is also the root cause of a separately-filed
defect (REQ-005): `_handleImport()` maps `row['importedId']` by literal
key name, which no real export has, so every row's unique key collapses to
`''` and each upsert overwrites the last.

## Decision Drivers

* `/Users/dennislwm/fx-git-pull/13pyholofoil.wiki/decisions/adr-01-explore-shiny-data-without-sql-views.md`
  -- Context and Problem Statement: real `ShinyExport-*.json` records are
  flat but carry `product_name`, `set_name`, `brand_name`, `rarity`,
  `grade_type`, `group_name`, `tcgplayer_id`, `pricecharting_id`,
  `doubleholo_id`, etc.; Decision Outcome chose "single flat table -- one
  row per JSON record, matching the source shape 1:1" (for
  catalog-resolved sources) precisely so no field of the real export is
  lost.
* `/Users/dennislwm/fx-git-pull/13pyholofoil/input/ShinyExport-20260802.csv`
  -- read directly: header line confirms the 22 real columns above, none
  matching holovault's current three.
* `/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:11-16`
  -- `CollectionItems` declares exactly `importedId`/`name`/`extra`.
* `/Users/dennislwm/fx-git-pull/16holovault/lib/screens/collection_list_screen.dart:71-75`
  -- `_handleImport` maps `row['importedId']`, `row['name']`, `row['extra']`
  by literal CSV/JSON key name, not a catch-all of remaining fields.
* `/Users/dennislwm/fx-git-pull/16holovault.wiki/decisions/adr-01-persistence-choice.md:74-76`
  -- ADR-01's own Neutral consequence: "both options still require
  holovault to design its own schema from scratch -- neither carries over
  `13pyholofoil`'s actual table/column shapes, only the *pattern* of
  validating them," confirming schema shape was left explicitly undecided.
* [drift's type converters docs](https://drift.simonbinder.eu/type_converters/)
  -- verified via WebFetch: drift ships a built-in
  `JsonTypeConverter`/`JsonTypeConverter2` helper for storing structured
  JSON in a single TEXT column and reading it back typed.

## Considered Options

* Option 1: Native typed columns per field -- add a real, fully-declared
  column to `CollectionItems` for every field in the real export
  (`../13pyholofoil/input/ShinyExport-20260802.csv`, read directly to
  confirm both header and sample values):

  | CSV column | drift type | Notes (from real sample rows) |
  |---|---|---|
  | `id` | `TextColumn` (unique) | already `importedId`, fixed by REQ-005 |
  | `product_name` | `TextColumn` | already `name` |
  | `set_name` | `TextColumn` | |
  | `brand_name` | `TextColumn` | |
  | `discriminator` | `TextColumn.nullable()` | empty in both sample rows |
  | `rarity` | `TextColumn` | |
  | `quantity` | `IntColumn` | sample values `2`, `20` |
  | `value_total` | `RealColumn` | sample `10765.74` |
  | `value_per_unit` | `RealColumn` | sample `5382.87` |
  | `value_currency` | `TextColumn` | sample `SGD` |
  | `paid_total` | `RealColumn` | |
  | `paid_per_unit` | `RealColumn` | |
  | `paid_currency` | `TextColumn` | |
  | `grade_type` | `TextColumn` | |
  | `grade_subtype` | `TextColumn` | |
  | `group_name` | `TextColumn` | |
  | `group_wishlist` | `BoolColumn` | sample value literal `false` |
  | `tcgplayer_id` | `TextColumn.nullable()` | sample rows show a numeric ID string AND the literal text `null` -- the CSV encodes "no ID" as the four-character string `null`, not an empty cell; the parse step must convert that literal to a real `null`, not store it as text |
  | `pricecharting_id` | `TextColumn.nullable()` | same `null`-literal handling as `tcgplayer_id` |
  | `doubleholo_id` | `TextColumn.nullable()` | same `null`-literal handling |
  | `date_added` | `DateTimeColumn` | sample `2026-01-18T22:45:41.075`, ISO 8601 |
  | `tag` | `TextColumn.nullable()` | empty in both sample rows |

  `last_updated`: NOT proposed as a column. In pyholofoil it is
  transform-internal bookkeeping added by `transform.py`, not a source
  export field (`app/transform.py:112`, comment) -- there is no evidence
  holovault needs the same bookkeeping yet, so this ADR does not add it.
  Add later, separately, if a real need surfaces.

  Mechanism: every column above must exist AND be typed
  in `CollectionItems` before any import that touches it can run --
  drift's generated companion API is statically typed per column.

  `parseImportFile()` (`collection_list_screen.dart:26-46`) already
  stringifies every value for BOTH formats before Option 1 would ever see
  it: the JSON branch maps every value through `value?.toString()`
  (line 33), and the CSV branch is `String`-typed by construction (`csv`
  package cells). So the coercion Option 1 needs is NOT "JSON type ->
  column type" -- it is "already-stringified value -> column type," the
  same problem for both formats. One shared coercion step, keyed by
  target column type, applied after `parseImportFile()` and before
  `upsertItem()`: `double.parse()` for `RealColumn` (`value_total`, etc.),
  `int.parse()` for `IntColumn` (`quantity`), `bool.parse()` for
  `BoolColumn` (`group_wishlist`; `dart:core`'s default,
  `caseSensitive: true`, already matches the lowercase `'false'` sample --
  no override needed), `DateTime.parse()` for `DateTimeColumn`
  (`date_added`, already
  ISO 8601), and the literal-`"null"`-string-to-real-`null` check above
  for the three nullable ID columns -- run before any of the type
  parsers above, since `int.parse('null')` throws rather than returning
  null.

  One genuine asymmetry: JSON's real `null` DOES survive today without
  extra handling -- `value?.toString()` short-circuits on a null value
  and returns null, not the string `"null"` -- so the literal-string
  check above is CSV-only; a JSON import's `null` never needs it. CSV has
  no native null representation, which is why its export encodes "no ID"
  as the four-character string `null` in the first place.

  Adding a column later is a real drift schema migration:
  bump `schemaVersion`, add a `MigrationStrategy.onUpgrade` step calling
  `Migrator.addColumn()` (verified via
  [drift's migration docs](https://drift.simonbinder.eu/Migrations/)) --
  not a one-line change, and not something the import call itself can
  do on the fly. Column existence/type errors are compile-time, not
  runtime -- an unmigrated field is a build failure, not a bad import.
  Mirrors pyholofoil's "single flat table matching the source shape 1:1"
  outcome, but NOT its mechanism: pyholofoil's own `_check_schema()` types
  every column `TEXT` and derives the column SET dynamically from
  `records[0].keys()` at import time (`transform.py:280-297`) -- it never
  declares columns or types ahead of time the way Option 1 must.
* Option 2: `drift`'s `JsonTypeConverter`/`JsonTypeConverter2` on one TEXT
  column -- store the remaining record as structured JSON without adding
  a column per field. Mirrors pyholofoil's real mechanism (schemaless, no
  per-column type declared ahead of time), not just its flat-table
  outcome -- see the note under Option 1.

## Decision Outcome

Not decided by this proposal -- left to GATE B. Recommendation: **Option
1**. ADR-01(holovault)'s own driver is "efficiently browsable/searchable/
sortable," which native typed columns satisfy directly via SQL (sort by
`value_total`, filter by `rarity`, etc.) -- Option 2's blob loses that for
anything inside it. Option 1 also directly mirrors pyholofoil's own
Accepted precedent (flat table, real columns, not a schemaless blob) for
the same catalog-resolved-source problem.

### Consequences

* Good (Option 1), because every field is natively sortable/filterable in
  SQL, satisfying ADR-01(holovault)'s stated driver without a JSON-parsing
  step at query time.
* Good (Option 1), because it directly fixes REQ-005's root cause: once
  `CollectionItems` has a real `id` column (matching the export's actual
  unique key), `_handleImport()`'s column mapping can be corrected against
  real names instead of guessed ones.
* Bad (Option 1), because every future export field added by pyholofoil
  (or a new TCG source) requires a schema migration -- an ongoing
  maintenance cost Option 2 (adding it to the blob) would not have.
* Neutral, because this ADR does not decide re-import supersession
  semantics (Deferred, ADR-02) or override-field merge (Held, ADR-03) --
  both stay exactly as already gated.

## References

`/Users/dennislwm/fx-git-pull/13pyholofoil.wiki/decisions/adr-01-explore-shiny-data-without-sql-views.md`;
`/Users/dennislwm/fx-git-pull/13pyholofoil/input/ShinyExport-20260802.csv`;
[drift type converters](https://drift.simonbinder.eu/type_converters/);
`decisions/adr-01-persistence-choice.md` (Accepted, 2026-07-30).
