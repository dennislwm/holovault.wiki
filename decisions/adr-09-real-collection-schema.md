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

* Option 1: Native typed columns per field -- add a real `TextColumn`/
  `RealColumn` to `CollectionItems` for `product_name`, `set_name`,
  pricing, grading, and catalog-lookup IDs, mirroring pyholofoil's own
  chosen "single flat table matching the source shape 1:1."
* Option 2: `drift`'s `JsonTypeConverter`/`JsonTypeConverter2` on one TEXT
  column -- store the remaining record as structured JSON without adding
  a column per field, mirroring pyholofoil's own schemaless `products`
  table ("whatever the first record's keys are, only `id` load-bearing").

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
