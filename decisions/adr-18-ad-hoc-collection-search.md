---
status: Accepted
date: 2026-08-13
deciders: dennislwm
---

# User wants to search their collection by an ad hoc, never-before-typed criterion, not be limited to whatever fixed filter chips a developer has already built for a different screen

## Context and Problem Statement

`CollectionListScreen` (ADR-04) has no search or filter surface at all
(confirmed: `grep -in "search\|TextField" lib/screens/collection_list_screen.dart`
returns zero matches). `ValueTrendScreen` (ADR-12/REQ-015,019,020,022) added
filter chips, but only for a fixed, developer-enumerated field set (Set,
Rarity, Grade type, Exclude sealed) on that one screen -- a genuinely new
question ("which items cost more than their current value," "items added
in the last 30 days") still has no path except a developer adding another
dropdown somewhere.

Reframed from `13pyholofoil` ADR-28 ("a genuinely new question the
operator hasn't asked before still has to be typed as raw SQL from
scratch"), stripped of its LLM/MCP/natural-language mechanism entirely --
the underlying problem this ADR keeps is only "an ad hoc criterion has no
path to an answer without a developer adding a new fixed control first."
pyholofoil's own ADR-28 explicitly distinguishes this from persisting/
replaying an already-authored query (its ADR-07) as "a capability class
neither prior ADR considered" -- the same distinction applies here against
holovault's ADR-12 (a fixed, enumerated filter-chip mechanism for one
screen, not ad hoc criteria).

## Decision Drivers

* `lib/screens/collection_list_screen.dart` -- grepped directly: no
  `search`/`TextField` reference anywhere. No ad hoc query surface exists
  in the app today.
* `decisions/adr-12-collection-value-trend-visualization.md` -- read in
  full: its Decision Outcome scopes only `ValueTrendScreen`'s fixed filter
  chips (Set/Rarity/Grade type/Exclude sealed). Does not overlap with this
  ADR's ad hoc/never-enumerated criterion, the same category-tier
  distinction pyholofoil's ADR-28 draws against its own ADR-07.
* `reference/shiny/collection-list.md` -- human-saved Shiny screenshot
  note: the collected-items list header shows "count, results value,
  **search**, sort/filter/details controls" as distinct elements -- real
  prior art in the same UI domain treating search as its own control, not
  folded into sort/filter.
* https://drift.simonbinder.eu/sql_api/custom_queries -- verified via
  fetch: `customSelect`/`customSelectStream` run raw SQL with
  parameter-bound `Variable`s, returning untyped rows the caller parses
  manually (`row.read<T>('column')`). `customStatement` covers advanced
  statements outside the fluent API. `drift` is already an installed
  dependency (ADR-01) -- no new package for this mechanism.
* https://pub.dev/packages/local_query_filter -- verified via fetch: "a
  type-safe, composable query engine for client-side filtering, searching,
  sorting, and pagination of in-memory collections in Dart and Flutter."
  160 pub points, published 5 months ago, but only 18 weekly downloads --
  thin adoption relative to the drift mechanism, which needs no new
  dependency at all. Not currently a `pubspec.yaml` dependency.
* `lib/database/database.dart:27-52` -- `CollectionItems`' columns
  (`rarity`, `valueTotal`, `valuePerUnit`, `paidTotal`, `paidPerUnit`,
  `dateAdded`, etc.) are the real fields either option's criteria would
  reference -- both options operate on the same already-typed schema, no
  migration needed either way.
* https://pub.dev/documentation/local_query_filter/latest/ -- verified via
  fetch: `local_query_filter`'s `QueryFilter` class accepts a `searchTerm`
  string plus a `searchFieldsExtractor` function ("returns a list of field
  values to search within," e.g. `(p) => [p.name]`) -- a real, documented,
  case-insensitive multi-field free-text mode, not a per-clause field
  selection. Confirms Option 2 can offer free-text search genuinely
  parallel to Option 1's, not just structured clauses.
* SQLite's comparison operators (`>`, `<`, `>=`, `<=`, `=`/`==`, `!=`/`<>`)
  and `LIKE` are core SQL syntax, not a drift-specific feature -- confirmed
  against [SQLite's own expression grammar](https://www.sqlite.org/lang_expr.html)
  (`comparisonOperator` and `LIKE` are both listed as standard expression
  operators). The comparison operators are directly expressible through
  `customSelect`'s already-verified mechanism (operator emitted into the
  raw SQL string, only the value parameter-bound via `Variable`) -- this
  extends the same confirmed equality-binding example
  (`WHERE category = ?`) drift's own docs demonstrate, so it is verified,
  not inferred.
  **The `LIKE` free-text fallback is NOT independently confirmed against
  drift's own documentation** -- drift's `customSelect` docs page
  demonstrates plain equality binding only, with no `LIKE`/wildcard
  example. Binding a pre-wrapped `'%value%'` string as the parameter
  (rather than writing wildcards into the SQL text) is standard SQLite
  parameter-binding practice, not something `customSelect` needs to
  special-case since it forwards bound values unmodified -- but this is
  reasoning from the already-verified raw-binding primitive, not a
  citation to a source that demonstrates it. Flagged here per this wiki's
  citation-verification rule rather than stated as settled fact.

## Considered Options

* Option 1: free-text search bar, drift `customSelect` -- one `TextField`
  below ADR-17's Collection Distribution card, still above the item list
  (distribution stays the fixed at-a-glance summary; search sits directly
  before the scrollable content it filters); two input shapes, both parsed into one WHERE clause
  and executed via `customSelect` directly against the local SQLite file,
  zero new dependency:
  - **Structured clause** (`field operator value`, no separator token
    needed since SQL comparison operators are self-delimiting): numeric/
    date fields (`valueTotal`, `valuePerUnit`, `paidTotal`, `paidPerUnit`,
    `quantity`, `dateAdded`) accept `>`, `<`, `>=`, `<=`, `=`, `!=`; text
    fields (`rarity`, `gradeType`, `setName`, `name`) accept `=` (also
    written `:`) and `!=` -- e.g. `value>100`, `quantity<=2`,
    `rarity!=Sealed`. Every operator maps directly to standard SQL
    comparison syntax, verified against
    [drift's parameterized query docs](https://drift.simonbinder.eu/sql_api/custom_queries)
    (`customSelect` accepts a raw SQL string plus bound `Variable`s -- any
    operator valid in a SQLite WHERE clause is valid here, since the
    operator is emitted into the SQL string verbatim while only the value
    is parameter-bound).
  - **Free-text fallback**: input matching neither a recognized field name
    nor an operator character falls back to
    `name LIKE ?` with the parameter pre-wrapped as `'%<input>%'` -- e.g.
    typing `Charizard` finds every item whose name contains it, no field
    prefix needed. One additional `if` branch in the same parser, no new
    widget, no new dependency. **Not independently confirmed against
    drift's own docs** (see Decision Drivers) -- standard SQLite
    parameter-binding practice, reasoned from `customSelect`'s already-
    verified raw-binding mechanism, not a cited demonstration.
  Needs a small parser (structured-clause detection, operator-to-SQL
  mapping, free-text fallback) and syntax-hint text -- more code to own
  than a structured builder, but a single familiar text-input interaction
  covering both plain-name search and precise field comparisons.
* Option 2: structured filter builder, `local_query_filter` -- same
  placement as Option 1 (below the Collection Distribution card, above
  the item list); two input shapes, both composed at runtime via
  `local_query_filter`'s typed constraint composition over the
  already-loaded `List<CollectionItem>`, zero new UI-only surface beyond
  the widgets below:
  - **Add clause (sequential picker)**: tapping "+ Add clause" first shows
    a field dropdown (`Value`, `Paid`, `Quantity`, `Days held`, `Rarity`,
    `Grade type`, `Set name`); picking a field reveals an operator
    dropdown scoped to that field's type (numeric/date fields:
    `>` `<` `>=` `<=` `=` `!=`; text fields: `=` `!=`) -- shown only
    after the field, so no invalid field/operator combination (e.g. `>`
    on a text field) can ever be selected; picking an operator reveals
    the value input last (a number field for numeric/date, a dropdown of
    real distinct values for text fields, scoped to items still matching
    every clause already added -- not the full unfiltered collection, so
    picking a second clause's value never offers a value that would
    already yield zero results). Three sequential steps, not three
    simultaneous dropdowns.
  - **Free-text search**: a plain search input at the top of the builder
    (above any clause rows), wired to `QueryFilter`'s own `searchTerm` +
    `searchFieldsExtractor` (`(item) => [item.name, item.setName]`) --
    genuinely parallel to Option 1's free-text fallback, verified against
    `local_query_filter`'s real documented API (see Decision Drivers), not
    a per-clause field selection. Note: Option 2's `searchFieldsExtractor`
    covers two fields (`name`, `setName`); Option 1's `LIKE` fallback
    covers `name` only -- both are developer-fixed field sets (neither
    lets the user pick which fields to search), so this is a scope
    difference, not a mechanism difference. The search input is
    independent of the clause builder -- no clause needs to be added to
    use it, and it applies with zero clauses present. When both are
    active simultaneously, they narrow together (AND): a result must
    match the search text AND every added clause, same combination logic
    as the clause rows already use among themselves.
  New dependency with thin real-world adoption (18 weekly downloads,
  unverified this pass) and more UI surface to build (sequential
  field/operator/value pickers, add/remove rows, a separate search input)
  than Option 1's single text field.

## Decision Outcome

Option 2 (structured filter builder + free-text search, `local_query_filter`)
-- Accepted at GATE B by the operator, 2026-08-13.

### Consequences

* Good (Option 1), because it needs no new dependency, matches the Shiny
  reference's own "search" pattern, and runs directly against the local
  SQLite file with no in-memory duplication of the collection.
* Good (Option 2), because a structured builder needs no query-language
  syntax for the user to learn, and `local_query_filter`'s typed
  constraint composition avoids hand-writing a parser.
* Bad (Option 1), because the mini query language (`value>100`,
  `rarity:Sealed`) is bespoke syntax the app must document and parse
  correctly, and a malformed clause needs graceful handling.
* Bad (Option 2), because `local_query_filter`'s real-world adoption is
  thin (18 weekly downloads against a 5-month-old publish date) for a
  capability drift's already-installed `customSelect` can also provide,
  and the per-clause dropdown UI is more surface to build and maintain.
* Neutral, because both options operate on the same already-typed
  `CollectionItems` columns -- no schema change either way, and either
  could later be replaced by the other without touching the underlying
  data model.

## References

`lib/screens/collection_list_screen.dart`; `lib/database/database.dart`;
`decisions/adr-12-collection-value-trend-visualization.md`;
`reference/shiny/collection-list.md`;
[Custom queries on drift.simonbinder.eu](https://drift.simonbinder.eu/sql_api/custom_queries);
[local_query_filter on pub.dev](https://pub.dev/packages/local_query_filter).

Option 1 mockup: [`mockups/adr-18-option-1-searchbar-customselect.html`](../mockups/adr-18-option-1-searchbar-customselect.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-18-option-1-searchbar-customselect.html)).

Option 2 mockup: [`mockups/adr-18-option-2-filterbuilder-localqueryfilter.html`](../mockups/adr-18-option-2-filterbuilder-localqueryfilter.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-18-option-2-filterbuilder-localqueryfilter.html)).

## Gate A Findings

Permission prompts: none — all calls this session (Read, Bash grep/find/ls, WebFetch to drift.simonbinder.eu and pub.dev) matched this session's allowed tool usage; no prompts were triggered.

**Verdict: Pass**

Wiki placement ladder: Two genuine, substantively different mechanisms (SQL-string parsing over `customSelect` vs. in-memory typed constraint composition via a new package) with a real rejected-alternative-that-could-recur shape — correctly an ADR, not a Conventions.md row or Deferred.md entry.

Citation verification:
- `grep -in "search\|TextField" lib/screens/collection_list_screen.dart` — re-ran independently, zero matches. Claim confirmed.
- `lib/database/database.dart` columns (`rarity`, `valueTotal`, `valuePerUnit`, `paidTotal`, `paidPerUnit`, `dateAdded`) — read directly, all present as claimed. Confirmed.
- drift `customSelect`/`customSelectStream`/`customStatement` claim — confirmed against the actual docs page. Accurate.
- `local_query_filter` pub.dev stats — 160 pub points and "published 5 months ago" both confirmed via WebFetch. The specific "18 weekly downloads" figure could not be independently confirmed (pub.dev renders that chart via JS). Non-blocking: secondary supporting point, not decisive to either option's core mechanism claim.
- ADR-12 scope claim — confirmed: Option 2 built a minimal filter UI scoped to an enumerated field set, not ad hoc criteria. Accurate distinction.
- pyholofoil ADR-28 citation — read in full, quotes verbatim, genuine reframe (LLM/MCP/NL mechanism stripped, two Dart-native mechanisms proposed instead) — not a Dummy alternative.

Anti-Practices / Definition of Done: no Dummy alternative, no Sprint-or-rush, mechanism-scope check passes (both options are general, not hardcoded to one instance).

Invariants: none broken (checked against `Implementation.md`'s 6 documented invariants — none concern search/filter surfaces).

Mockup check: `Mockup: Option 1 -- mockups/adr-18-option-1-searchbar-customselect.html, exists` / `Mockup: Option 2 -- mockups/adr-18-option-2-filterbuilder-localqueryfilter.html, exists`.

Feasibility check: `Feasibility: customSelect renders the mock's layout as shown` / `Feasibility: local_query_filter renders the mock's layout as shown`.

Coverage: N/A — GATE A only, Decision Outcome still Pending GATE B.

## Gate A Findings (revise-once, on operator/free-text expansion)

First pass: **Revise** — Option 1's free-text `LIKE` fallback was overstated as "already verified" via drift's `customSelect` docs, when those docs only demonstrate plain equality binding, no `LIKE`/wildcard example.

Second pass (final, revise-once budget): **Pass** — the hedge is consistent everywhere the `LIKE` fallback is discussed (Decision Drivers, Option 1's body, the mockup callout), all stating it is "NOT independently confirmed against drift's own docs" and distinguishing it from the confirmed equality-binding/comparison-operator claim. Nothing backslides into asserting the `LIKE`/wildcard case as settled fact; the SQLite grammar citation only supports that `LIKE` is standard SQL syntax, not that drift's binding demonstrably handles it. The hedge stays usable as a real decision driver rather than hedging into uselessness. `Implementation.md`'s 6 invariants re-checked, none concern search/filter. Mockups and prior Anti-Practices findings unaffected, untouched by this revision.

## Gate A Findings (fresh revision, Option 2 made explicit)

Permission prompts: none — WebFetch to pub.dev/documentation and pub.dev/packages, Read, and Bash `ls` all match this session's allowed tool usage; no prompts were triggered.

**Verdict: Pass**

Independent re-verification of the `local_query_filter` API citation: WebFetch of `https://pub.dev/documentation/local_query_filter/latest/` confirms `QueryFilter` exposes both `searchTerm` (string) and `searchFieldsExtractor` (a function returning a list of field values, e.g. `(p) => [p.name]`), described as case-insensitive multi-field text search, executed after constraints and before sorting. Matches the ADR's Decision Drivers claim and Option 2's body text verbatim — not overstated.

Material-difference check: Option 2's `searchFieldsExtractor` is developer-configured (`(item) => [item.name, item.setName]`, two fields) versus Option 1's fallback, hardcoded to `name` only (one field). Both are non-user-selectable, code-fixed field sets. Real scope difference (1 vs 2 fields), not a category difference from Option 1's mechanism — "genuinely parallel" framing holds. Noted explicitly in the ADR body per this finding.

Add-clause sequential-picker internal consistency: the flow-hint's operator scoping matches both the Decision Drivers text and Option 1's operator list verbatim. No contradiction found.

Mockup check: `Mockup: Option 2 -- mockups/adr-18-option-2-filterbuilder-localqueryfilter.html, exists`. Contains a search-bar element above the clause rows and a flow-hint describing the sequential field->operator->value picker, matching the ADR's textual claims.

Feasibility: `Feasibility: local_query_filter's searchTerm/searchFieldsExtractor renders the mock's search-bar element as shown`.

Invariants: none broken (unchanged, re-checked). No new Dummy-alternative, Sprint-or-rush, or wiki-placement issues introduced by this revision.
