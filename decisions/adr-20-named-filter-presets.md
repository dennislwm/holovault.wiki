---
status: Accepted
date: 2026-08-14
deciders: dennislwm
---

**Notes:** discovered via loop-inbox RESEARCH brief (category gap, no
pyholofoil precedent). GATE A: Pass (1 revision -- corrected an inaccurate
"identical UI" claim about the two mocks' saved-preset list affordances).
GATE B: Edit -- swap chip-row/vertical-list preset UI for a dropdown
(both options), re-ran GATE A: Pass. Accept -- Option 1
(`shared_preferences` JSON list), 2026-08-14. REQ-037 implemented,
GATE C: Pass, see loop-work@aaba6e3.

# User wants to save a named filter and reapply it later, not have SearchFilterBar silently overwrite its one live state on every edit

## Context and Problem Statement

`SearchFilterBar` (ADR-19, REQ-034) persists exactly one live search term
+ clause list per tab, keyed by `prefsKeyPrefix` in `shared_preferences`
(`lib/widgets/search_filter_bar.dart:45-46,69-76`). Editing the search bar
or adding/removing a clause overwrites that single stored state
immediately (`_persist()` runs on every change). There is no way to keep
more than one filter configuration around: switching from "cheap Charizards"
to "sealed sets I'm tracking" and back means retyping both searches every
time. `Implementation.md`'s "Shared filter-input mechanism" invariant
confirms each screen persists "its own search term and clause list"
(singular) -- the gap is real, not already covered.

## Decision Drivers

* `lib/widgets/search_filter_bar.dart:45-46` -- `_searchKey`/`_clausesKey`
  are exactly one string key pair per `prefsKeyPrefix`; `_load()`/
  `_persist()` read and write a single search term + single clause list,
  confirming no list-of-named-entries structure exists today.
* `decisions/adr-19-unify-filter-input-across-tabs.md` -- Context and
  Decision Outcome scope only "same interface everywhere" plus single-state
  restart persistence; named/multi-entry presets are outside its Considered
  Options.
* `Implementation.md`'s "Shared filter-input mechanism" invariant --
  states singular per-screen persistence; this ADR's accepted option must
  update that invariant entry to describe the new multi-entry shape.
* `../13pyholofoil.wiki/Decisions.md` and `decisions/*.md` -- grepped for
  "preset", zero hits; this is a category gap, not a reframe of an
  existing sibling decision.
* `https://pub.dev/packages/shared_preferences` -- `setString`/`getString`
  confirmed; JSON-encoding a structured list under one key is the
  documented approach for non-primitive data, the same mechanism
  `search_filter_bar.dart:69-76` already uses for the single-entry case.
* `https://pub.dev/packages/drift` -- confirmed drift supports turning a
  SQL query into an auto-updating stream via `watch()`; a new table of
  named rows with reactive queries is a real, documented capability, not
  an assumed one.
* `pubspec.yaml:12-20` -- `drift: ^2.34.3` and `shared_preferences: ^2.5.5`
  are both already-installed dependencies; neither option adds a new
  package.
* `reference/shiny/collection-list.md` and the Shiny app itself -- checked
  for named/saved filter presets, no relevant material found; supplementary
  source only, not a blocker per this wiki's Discover source section.

## Considered Options

* Option 1: `shared_preferences` JSON list -- extend the existing
  single-entry persistence directly: store a JSON-encoded `List` of
  `{name, searchTerm, clauses}` maps under one new `shared_preferences`
  key per `prefsKeyPrefix` (e.g. `${prefsKeyPrefix}_presets`), alongside
  the existing live-state keys, which stay unchanged. A `DropdownButtonFormField`
  near the search bar lists saved preset names; selecting one copies that
  entry's `{searchTerm, clauses}` into the live state (triggering the
  existing `_persist()`/`_recompute()` path unchanged); each dropdown item
  carries a trailing delete icon that removes it from the list. "Save as"
  writes the current live search+clauses into the list under a typed name.
  Same serialization shape `SearchClause.toJson()`/`.fromJson()` already
  provides.
* Option 2: `drift` reactive table -- add a new `FilterPresets` drift
  table (columns: `prefsKeyPrefix`, `name`, `searchTerm`, `clausesJson`)
  in the same `AppDatabase` (`lib/database/database.dart:54-58`, same
  SQLite file as `CollectionItems`), migrated in via a `schemaVersion`
  bump (currently 3) and an `onUpgrade` step. `SearchFilterBar` watches
  this table (`watch()` stream, filtered `WHERE prefsKeyPrefix = ?`)
  instead of reading a `shared_preferences` list, so the dropdown updates
  reactively. Same dropdown + trailing-delete-icon + "Save as" UI as
  Option 1, different storage engine and read path.

Mocks: [Option 1](../mockups/adr-20-option-1-shared-preferences-json-list.html)
([rendered](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-20-option-1-shared-preferences-json-list.html)),
[Option 2](../mockups/adr-20-option-2-drift-table-reactive.html)
([rendered](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-20-option-2-drift-table-reactive.html)).
Both mocks now show the same dropdown-based preset picker (closed and
open states, trailing delete icon per item, unchanged search bar/clause
row/add-clause chip/results). Option 2's mock keeps one deliberate delta:
a "Live" badge next to the dropdown, the only visual cue tied to its
reactive `watch()` storage.

## Decision Outcome

Chosen: **Option 1 -- `shared_preferences` JSON list**, with a
`DropdownButtonFormField` preset picker (trailing delete icon per item)
per GATE B's edit. It is the direct
extension of the exact single-entry persistence mechanism
`SearchFilterBar` already uses (`_persist()`/`_load()`, `SearchClause.
toJson()`/`.fromJson()`), needs no schema migration, and a per-tab preset
list is small (a handful of named entries, not a growing dataset) --
`drift`'s query/migration machinery buys nothing at this scale. Option 2
stays available later if the preset list needs cross-tab querying or grows
large enough that a flat JSON blob becomes awkward to search.

This ADR does not supersede ADR-19 -- it adds an optional save/apply layer
on top of `SearchFilterBar`'s existing single live state, which is
untouched. `Implementation.md`'s "Shared filter-input mechanism" invariant
gets an additive amendment (multi-entry named presets alongside the
existing single live state), not a replacement.

### Consequences

* Good (Option 1), because it reuses `SearchFilterBar`'s existing
  serialization (`SearchClause.toJson()`/`.fromJson()`) and persistence
  pattern verbatim -- no new dependency, no schema migration, smallest
  diff.
* Good (Option 2), because a `drift` table gives typed storage and
  reactive `watch()` updates instead of a flat JSON blob read on every
  load, which would matter if the preset list needed to be queried,
  filtered, or shared across screens later.
* Bad (Option 1), because a flat JSON list has no query capability --
  renaming, deduplication, or lookups by name are all done by scanning the
  decoded list in Dart, not by the storage layer.
* Bad (Option 2), because it adds a new drift table + migration for a
  dataset (a handful of named presets per tab) that doesn't need a
  database's query capability, and a schema migration is a real ongoing
  cost this feature doesn't justify.
* Neutral, because both options leave `SearchFilterBar`'s live-state
  search+clause mechanism (ADR-19) completely untouched -- presets are an
  additive save/apply layer, not a replacement for the live state.

## References

`lib/widgets/search_filter_bar.dart`; `lib/collection_search.dart`;
`decisions/adr-19-unify-filter-input-across-tabs.md`; `Implementation.md`.

## Gate A Findings

Permission prompts: none.

**Verdict: Pass** (after 1 revision)

1. All Decision Drivers verified against actual code/docs: `search_filter_bar.dart:45-46,69-76` single-entry persistence, ADR-19's scope, `Implementation.md`'s invariant wording, zero "preset" hits in pyholofoil, `pubspec.yaml` dependency pins -- all hold as stated.
2. Genuine 2-option decision, no disguised status quo, no Dummy alternative.
3. `Invariants: none broken` -- additive amendment to the Shared filter-input mechanism invariant, existing single live-state persistence untouched.
4. `Mockup: Option 1 -- exists` / `Mockup: Option 2 -- exists`.
5. `Feasibility: Option 1 mechanism renders the mock's layout as shown` / `Feasibility: Option 2 mechanism renders the mock's layout as shown`.
6. First pass found the References section overstated mock similarity ("identical UI... storage architecture only") when the two mocks differ in real interaction design (chip row + inline delete vs. vertical list + manage menu + Live badge) -- corrected to name the actual deltas. Re-verified fix matches both mock files exactly; no other section relied on the old claim.

No blocking findings.

### Re-verification (GATE B Edit -- dropdown UI)

**Verdict: Pass**

Human asked to swap the chip-row (Option 1) / vertical-list (Option 2)
preset UI for a dropdown, since both options carry the same underlying
`{name, searchTerm, clauses}` data. Both mocks regenerated: dropdown with
a trailing delete icon per item, shown closed and open; Option 2 keeps a
"Live" badge next to the dropdown as its one deliberate visual delta.
`FilterPresets`-in-`AppDatabase` claim (`lib/database/database.dart:54-58`,
`tables: [CollectionItems, CollectionItemOverrides]`, `schemaVersion => 3`
at line 66) verified against the file. No stale chip-row/vertical-list
reference remains outside this findings history. No blocking findings.
