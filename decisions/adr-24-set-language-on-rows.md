---
status: Accepted
date: 2026-11-07
deciders: dennislwm
---

**Notes:** GATE A: run 1 Revise (coverage counts, Option 3 store), run 2 Pass. Revised again on 2026-11-07 after the operator's review, which corrected four claims (filter, sort and cell premise; parsing validation; the search box scope; the comparison states) and added a link-versus-copy driver. GATE A run 3: Pass, with two non-blocking notes (the three external docs claims stay unverified, and the Jev scores could not be reproduced). Drafted by the loop from an inbox RESEARCH brief (set metadata on collection rows, source: the sibling repo 13pyholostatic). No pyholofoil ADR and no radar blip drove it. Mock for Option 3: [`mockups/adr-24-option-3-lookup-import.html`](../mockups/adr-24-option-3-lookup-import.html) ([raw](https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-24-option-3-lookup-import.html), [rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-24-option-3-lookup-import.html)); a layout reference reviewed at GATE B, not verifiable technical evidence, and not opened in a browser by the agent that built it.

# User wants each collection row to carry and filter by its set's language, not only the set name the import file prints

## Context and Problem Statement

An imported row carries `setName`, the set name as the source app printed it (a nullable text column, `lib/database/database.dart:32`). It carries no language, so the user cannot filter, sort or search the collection by language, and cannot show it as a column. The sibling repo `13pyholostatic` already keeps a reference file, `data/set_language.json`, that gives each set a language.

The user's own requirements, stated in this conversation: the fields are read-only reference data (not typed in by the user), they are filterable, sortable and searchable like regular and custom fields, and the design is extensible, so a later lookup table with a different key and shape is added by config, not by new filter or search code. The operator's leanings, not decisions: a lookup table built at build time, and each import row linked or looked up from it at run time.

What exists today, read directly (function bodies, not only names):

* **Filter, sort, cell text and the clause dropdown read a registry entry only through `name`, `type` and `value(row)`.** `_matchesClause` (`lib/collection_search.dart:198`), `customSortValue` (line 368), `customCellText` (line 386) and `distinctValuesForId` (line 297, which loops the in-memory rows and calls `value`) never call `column`. A lookup-derived entry shaped like a `CustomColumn`, with a `value` that reads the lookup from the row's set name, therefore takes the existing custom path with no new branch in those four. `SearchField` stays a closed enum for built-in fields only.
* **`CustomColumn.column` is storage-side.** It is a non-nullable function into the overrides table, called only from `lib/database/database.dart` at lines 113 (migration), 155 (save), 187 and 195 (`overrideRows`, used by the export) and 215 (`storedValues`). `CustomFieldsSection` builds one input per registry entry, and the custom-field export and import iterate the registry. A derived entry must be marked and skipped at those sites and in the form, or it would show as an editable input and be saved to the overrides table. This skip is shared by every option.
* **The free-text search box searches `name` and `setName` only** (`searchFieldsExtractor`, `collection_search.dart:285-288`, one extractor in `lib/`, reached from `SearchFilterBar` at `search_filter_bar.dart:200`). ADR-18 chose those two fields as code-fixed. No custom field is searched by it today. Adding language to it is a separate small decision, not part of the lookup mechanism.
* `REQ-043`'s note records a rejected alternative: "replacing the built-in set with a field-descriptor class (revisit if a third source of fields appears)". A lookup-derived field is that third source, but the registry already accommodates it as described above.
* `pubspec.yaml` declares no assets today. `tool/generate_overrides_schema.dart` (139 lines, run by `make gen-overrides`) already reads a JSON config with `jsonDecode`, fails generation on an unknown type, and writes `lib/database/overrides_schema.dart`.
* `overrides_config.json` declares six user-entered columns. No lookup concept exists.

## Decision Drivers

* **Coverage of the source file, verified with jq on the whole file.** `set_language.json` has 101 rows. All 101 have a `language` (`en` 43, `ja` 56, `zh-cn` 2). 88 have an `id.tcgdex`. 3 more (the promo sets `S-P`, `SM-P` and `XY-P`) have a name and an `id.artofpkm` but no tcgdex id. 91 have a `name` in total. 10 have only a language and an alias, with no id and no name. `language` is the only field with full coverage.
* **The file's shapes are irregular, so every option needs a defensive parser.** `name` is a string (88 rows), an object with `artofpkm` and `tcgdex` keys (3) or null (10). `id` is an object (91) or null (10). `alias.sizes` is an array (76) or null (26). The file is regenerated by another repo's make targets, so shapes can change. A parser that assumes a string name or an `id.tcgdex` fails on 13 of 101 rows today. Options 1 and 2 parse at app run time, so a bad shape can crash startup or blank every row. Option 4 parses at build time, so a bad shape fails the build before anything ships. Option 3 parses a user-picked file, so it must also refuse a bad file with a reason and keep the previous lookup. The validation work is therefore not unique to Option 3; what differs is where a failure lands.
* **A set name does not always resolve safely.** The file has 102 `shiny` aliases: 74 resolved `exact` and 28 resolved `jev` (a model pick, not an exact match). A wrong alias gives a wrong language silently, so a row with no exact match must show blank, not a guess.
* **Coverage follows the export the file was built from.** The README says `make language FILE=<collection export>` gives each set name in that export a language. A set that first appears in a later holovault import has no row until that command is re-run in 13pyholostatic. Inferred from the README; the export behind the file was not compared with the holovault imports.
* **Extensibility test case.** `data/snkrdunk.json` has a different key (`set.artofpkm` plus `item`, for example `189/S-P`, or a sealed product name) and a different shape (a nested `markets.snkrdunk` object with yen `prices` whose grade keys vary per row). The import's `discriminator` column carries printed numbers: `"267/S-P"` and `"262/172"` in `ShinyExport-20261031.json` at lines 151 and 175, while the first four rows seen have it empty. Whether sealed rows key on a product-name column holovault stores was not checked. None of the four options is config-only: each needs a parser or a generator reader per lookup. See the descriptor question in Decision Outcome.
* **Derived data must not sit in the overrides table.** That table is user-entered, keyed on `importedId` and survives re-imports. Lookup values are recomputed from the reference file, so they must not be stored as if the user had typed them.
* **Link versus copy.** Linking means the value is looked up from the row's set name each time the row is read. Copying means writing the value onto each imported row at import time. Jev judged "copying has a significant advantage over linking" at 0.35, below 0.5, so it is not adopted. The facts behind it: a copy needs new columns on `collectionItems` (a schema version bump with a migration and its test) and built-in field handling for filter, sort and cell text; its stored value stays as it was when the lookup file changes, until the next import or a backfill; and linking needs no schema change for Options 1 and 4 and is always current. A copy would make language an ordinary built-in column, which is its one advantage. It is not a numbered option because it differs from Options 1 to 4 in where the value lives, not in how the lookup is stored or refreshed.
* **Staleness.** The JSON changes when the 13pyholostatic make targets run. How a change reaches an installed app differs per option below. ADR-03 accepted the same class of cost for its generated schema.
* **Idempotency.** A re-import must not corrupt or duplicate anything (existing invariant); a lookup must not write to `collectionItems` or the overrides table.

## Considered Options

Each option was judged with Jev row M, once per option: is it a distinct mechanism that solves the problem, not the status quo or a no-op. Results: Option 1 0.88, Option 2 0.92, Option 3 0.86, Option 4 0.90. All are 0.5 or above, so all count toward the two-option minimum. Every option exposes the fields through a derived registry entry (see Context) and shares the skip at the storage sites and the detail form.

### Option 1: bundled JSON asset, parsed at startup into an in-memory map

Declare the JSON under `flutter: assets:` in `pubspec.yaml`, load it with `rootBundle.loadString` at startup, parse it into a map keyed by the alias name, and look each row up by `setName` through the derived entry. No schema change, no migration.

* Good: no schema bump and no migration; no generator change.
* Good: a new set arrives with a rebuild only.
* Bad: the parser runs on the device, so a malformed or newly shaped file can crash startup or blank every row unless each field is guarded; a bad bundled file is caught only when someone runs the app.
* Bad: a changed JSON needs a rebuild (inferred from the Flutter assets page; see Unverified). A second lookup means a second parse routine, map and registry entries.

### Option 2: drift lookup table populated from the asset, left-joined into `mergedItems`

Populate a drift table from the bundled asset and left-join it into the existing `mergedItems` view, so the fields arrive on every merged row as columns.

* Good: SQL-level join, native `.watch()` reactivity, same path as other merged columns. The existing `mergedItems` view already uses `leftOuterJoin` (proven locally).
* Bad: the join is not needed for filtering (the registry path already works), so this buys little for a schema version 5, a migration with its test, a change to the generator and the view, and a refresh step. The drift asset-copy example copies only `if (!await file.exists())` and describes no update mechanism, so the refresh would be new code.
* Bad: the same on-device parse risk as Option 1, and a second lookup with different columns means a second table, generator and view changes, a migration and a refresh step. Dominated by Options 1 and 4 on every scored axis.

### Option 3: import the lookup JSON through the file dialogs

Let the user import the lookup JSON through the file dialogs, the same pattern ADR-23 ships for custom-field values (a new "Import set lookup" overflow-menu item), and store it in a drift lookup table keyed on the alias name.

* Good: a new set reaches an installed app with no rebuild, and a bad file is refused with a reason while the previous lookup stays (the only option with a designed answer to a bad file).
* Good: a close template exists. The custom-field import is a 129-line module (`lib/custom_field_file.dart`) with a 291-line test file: parse the whole file, then write in one transaction and return the message to show. The overflow menu already has two items with handlers. The pattern is copied; the parser is not, because the existing one is tied to `importedId` rows and registry types (lines 64 to 107).
* Bad: the user must supply the file, and an invalid file must be refused cleanly (see the mock).
* Bad: a drift lookup table means a schema version bump (to 5), a migration step with its test, a third menu item with its handler and tests. The import must respect the invariant ADR-23 established and `Implementation.md` lists ("Custom-field import is validated whole-file, then written in one transaction"): parse and validate the whole file first, refuse all of it with a reason on any error, and only then replace the table's rows in one transaction, so a refused file leaves the previous lookup in place and a second import of the same file changes nothing. A preferences JSON blob would avoid the schema bump but could not be joined in SQL; it is not the named mechanism here.

### Option 4: extend the build-time generator to emit constant Dart maps

Extend `tool/generate_overrides_schema.dart` (the existing 139-line generator behind `make gen-overrides`) with a reader for the lookup JSON and an emitter of constant Dart maps, compiled in, behind a derived registry entry. The app does no parsing.

* Good: reuses a tool that already reads JSON with `jsonDecode`, fails the build on bad input, and has a make target; compile-time typed; no runtime parse; no schema change; the closest to the operator's "lookup table at build time" leaning.
* Good: a malformed or newly shaped file fails the build before anything ships, not on the device.
* Bad: every change to the JSON needs a regeneration and a rebuild, with no runtime signal if it is forgotten (the same cost ADR-03 accepted; mitigate by running it from the same command as the existing generation).
* Bad: a second lookup means a second reader and emitter in the generator, and the generator's input path is fixed to the repo root today, so the JSON must be copied into holovault.

## Decision Outcome

Chosen option: **Option 3** (import the lookup JSON through the file dialogs). GATE B: Accept, Option 3, by the operator on 2026-11-07; the reason was not stated, so none is recorded here. Implemented as REQ-052 on loop-work (commit f64b162); GATE C: Pass on 2026-11-07, so the status is Accepted. Not landed to main and not pushed. The ponytail ladder winner, labelled for the human gate, was **Option 4**, on rung 2 (already in this codebase). The generator exists, already reads JSON and fails closed, and needs no new runtime path, asset declaration or schema change. This replaces the earlier label (Option 1). That label rested on `rootBundle` being native (rung 4) and on a premise that was wrong; rung 2 outranks rung 4. Option 1 is close behind and is the choice if you would rather not extend the generator. Option 3 is the choice if a new set must reach the phone without a rebuild.

The open questions the brief left, and where they land:

* Set name to row: exact alias match only; a `jev` alias is a model pick and is not treated as an exact key (decide in the REQ whether to trust it).
* No match or no id: show blank. 10 of 101 rows have a language but no id and no name; 3 more have no tcgdex id (only an artofpkm id).
* A set new to a later import: reaches the app per the option's refresh path (rebuild for 1, 2 and 4; import for 3).
* Fields beyond `language`: `name` has 91 of 101 coverage and the tcgdex id 88 of 101 (the artofpkm id on the 3 promo sets is the key `snkrdunk.json` uses). Release date, serie and card count are not in this file (they are in `set_identity.json`, not chosen).
* Printed-number key for a later table: the `discriminator` column.
* **Free-text search box:** keep it at `name` and `setName` (ADR-18's fixed set) or add language. A one-line change to one extractor, the same for every option. Open for the operator.
* **Config descriptor for extensibility:** no option is config-only. The stated requirement is that a second lookup be added by config. A small config entry (file, key field, exposed fields) read by whichever mechanism is chosen would meet it, declared with the first lookup. This is not a new registry or a field-descriptor class: the existing registry already carries derived entries. Ponytail: build the one-entry config with the first lookup, since the requirement is explicit; do not generalise further until a second lookup exists.

## Option comparison

Requested at GATE B on 2026-11-07, run again after the operator's review corrected the option states. Scored with the `jev` skill's `score` shape, one call per option per axis (20 calls), on a 0 to 4 scale where a higher score is better for the option on that axis (so "effort" and "upkeep" are scored as less effort and less upkeep). Each cell is score (confidence). State was built only from this record's verified facts, including the file's shapes and how each option fails on a bad file. The scores are advice; Accept stays human and the mean is never a verdict.

| Axis | Option 1: asset, in memory | Option 2: drift table, view join | Option 3: file-dialog import | Option 4: generated const Dart |
|---|---|---|---|---|
| Effort to build (higher is less effort) | 2.03 (0.59) | 0.30 (0.76) | 0.48 (0.62) | 2.36 (0.49) |
| Code maintainability | 0.80 (0.34) | 0.27 (0.80) | 0.67 (0.45) | 0.70 (0.56) |
| Extensibility to other lookups | 1.96 (0.97) | 0.14 (0.90) | 0.35 (0.72) | 2.10 (0.42) |
| Upkeep over time (higher is less) | 1.11 (0.62) | 0.54 (0.56) | 1.73 (0.53) | 0.62 (0.48) |
| Reliability | 0.72 (0.40) | 1.01 (0.17) | 3.87 (0.91) | 1.87 (0.52) |
| **Unweighted mean score** | **1.32** | **0.45** | **1.42** | **1.53** |
| Mean confidence | 0.58 | 0.64 | 0.65 | 0.49 |

Superseded: an earlier 12-axis comparison (48 calls) scored these options on states that said the filter, sort and cell code branch per field source and that the bundled parsers need little validation. Both were wrong, so those scores are dropped, not carried forward. Its other axes (persistence, user friendliness, idempotency, risk, dependencies, benefit, performance, UI reactivity) were not re-run. "Benefit to the user" had confidence 0.00 for all four options in that run in any case. Skipped axes: public issues research (no issue-tracker evidence gathered) and library maturity, active maintenance and official-package status (no option adds a package).

Caveats: Option 2 reliability has confidence 0.17, under 0.2, so ignore that cell. Thin: Option 1 maintainability (0.34) and Option 4 extensibility (0.42). Scores move with the wording of the state: Option 4 extensibility went from 1.16 to 2.10 between two runs after the failure-mode and second-lookup text changed. Treat differences under about 0.5 as noise. Options 4, 3 and 1 are within 0.21 of each other on the mean. Option 2 is last on the mean, at 0.45, with confidence between 0.56 and 0.90 on four of its five axes.

## Consequences

* Good (any option): `language` becomes filterable, sortable and showable as a column, with no change to how the user enters data, by reusing the registry path in the filter, sort, cell text and clause dropdown code.
* Bad (any option): a derived marker and its skip at the storage sites (migration, save, export and import, `overrideRows`, `storedValues`) and the detail form is new code, and a missed site would show a read-only value as an editable field.
* Bad (any option): the 28 model-picked aliases and the 10 rows with no id or name mean some rows show a wrong or blank value; a wrong alias is silent.
* Bad (any option): coverage lags the export the file was built from until `make language` is re-run in 13pyholostatic.
* Good (Option 4): reuses the existing generator and fails the build on a bad file. Bad: a rebuild per change, and a forgotten regeneration gives no runtime signal.
* Good (Option 1): no schema or generator change. Bad: an on-device parse that can crash startup on a bad shape.
* Good (Option 3): no rebuild per change and a designed refusal path. Bad: a user step, a schema version 5 migration and new persistent state.
* Bad (Option 2): the most work for the least gain now that filtering does not need the view join.

## Unverified

* Flutter assets page (https://docs.flutter.dev/ui/assets/assets-and-images): a JSON file declared under `flutter: assets:` is bundled at build time and read with `rootBundle`. It does not say how an installed app gets a changed asset; "needs a rebuild" is inferred, not stated. Read by the discovery agent, not re-fetched.
* drift views page (https://drift.simonbinder.eu/dart_api/views/): a view "can reference columns from other tables". It does not say whether a view can sit over a runtime-populated table or over another view. Read by the discovery agent, not re-fetched.
* drift existing-databases page (https://drift.simonbinder.eu/examples/existing_databases/): copies a bundled SQLite file only if absent; no update mechanism described. Read by the discovery agent, not re-fetched.
* `local_query_filter` search matching: ADR-18 records, from its docs page, that the search term is matched against what `searchFieldsExtractor` returns. The package source was not read.
* The columns dialog and the `SearchFilterBar` field picker list ids through `columnIdsFor` (`collection_search.dart:343`); its callers were not read, so "a derived entry appears in the picker without new code" is inferred.
* How much code the defensive parser takes in each option, and how the generator would read a second file and write a second output, were not drafted.
* The Jev scores are advice and move with the wording of the state (see the comparison caveats); the Jev row M results were not reproduced.
* Shiny (https://getshiny.io) and the App Store listing were not fetched; `reference/shiny/` was not opened. The candidate adds no new widget beyond one menu item in Option 3.

## References

Evidence, verbatim from the discovery agent (urls and shapes, one per line), with corrections noted:

* `/Users/dennislwm/fx-git-pull/13pyholostatic/data/set_language.json` -- a JSON array of 101 rows (31 KB), each with a `language`. 88 have `id.tcgdex`, 3 have only `id.artofpkm`, 91 have a `name` (88 strings, 3 objects), and 10 have only a language and an alias (counted with jq by non-null value). Each row has an `alias[]` of {app:"shiny", name, resolved:{by:"exact"|"jev", ...}} plus `sizes` (an array on 76 aliases, null on 26). 28 aliases are resolved by "jev".
* `/Users/dennislwm/fx-git-pull/13pyholostatic/data/snkrdunk.json` -- key is `set.artofpkm` plus `item` ("189/S-P"). Per row `markets.snkrdunk.{id, currency:"JPY", title, fetched, resolved, prices:{A, B, PSA10, ...}}`. Grade-label keys vary per row.
* `/Users/dennislwm/fx-git-pull/13pyholostatic/README.md` -- steps 5 to 7: `make language` resolve order; `make snkrdunk` needs step 5 first; unresolved names are left out.
* `/Users/dennislwm/fx-git-pull/13pyholofoil/input/ShinyExport-20261031.json:151` -- `"discriminator": "267/S-P"`; line 175 has "262/172".
* https://docs.flutter.dev/ui/assets/assets-and-images -- JSON asset bundled at build time, read with `rootBundle.loadString`.
* https://drift.simonbinder.eu/dart_api/views/ -- a drift View can reference columns from other tables.
* https://drift.simonbinder.eu/examples/existing_databases/ -- bundling a SQLite file as an asset, copied only if absent.
* `Requirements.md` REQ-043 note -- "rejected: replacing the built-in set with a field-descriptor class (revisit if a third source of fields appears)".

Related: [ADR-03](adr-03-override-schema-extension.md) (build-time generation, overrides keyed on `importedId`), [ADR-23](adr-23-export-import-custom-fields.md) (file-dialog import pattern), [ADR-18](adr-18-ad-hoc-collection-search.md) (the fixed two-field search scope and the clause filter), ADR-19 and ADR-22 (filter, sort and columns, which would consume the result but do not decide it).
