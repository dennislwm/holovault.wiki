---
status: Approved
date: 2026-10-14
deciders: dennislwm
---

**Notes:** GATE B: Accept -- Option 1, 2026-10-14 (operator). GATE C: Pass on every REQ-042 slice (a) to (f), 2026-10-14; status Accepted. Drafted directly per operator instruction after a design
discussion (not via discovery). Option 2 judged with Jev row M: 0.67. GATE
A: Pass on run 3, after Revise twice (round 1: Extra defined, bar cell specified, Option 3
folded into Option 1 as a rejected sub-variant, stale notes and unverified
driver fixed; round 2: Option 2 feasibility stated, row cell placement rule
added, ADR-16 status wording corrected, persistence fallbacks stated,
Collection mock dialog matched to its rows). Jev on scope (columns dialog kept in this ADR: 0.50 vs
defer 0.42 at first, 0.81 vs 0.02 on re-ask; operator asked for it directly) and on the
Best Returns bar (specify a bar cell: 0.99).

# User wants to open any item, sort the list and choose which fields each row shows the same way on every tab, not a different row, tap and sort behaviour per screen

## Context and Problem Statement

The three tabs render "a list of the user's items" three different ways.
`CollectionListScreen` rows open `ItemDetailScreen` on tap; `ValueTrendScreen`
rows and `BestReturnsScreen` rows do not, so a user who spots an item in a
ranking cannot open it. Only Best Returns can sort, and only by its five
fixed columns; Collection and Value trend have no sort at all. Each row's
fields are fixed by the screen's author, and the user cannot choose which
fields appear or in what order. ADR-19 unified the filter input across the
tabs; the list those filters feed was left divergent (ADR-21 explicitly
scoped that out as "a separate, larger decision").

The operator (sole user and decider) asked for sort, per-screen column
choice and column reorder directly during the design discussion; that
request, not a discovery brief, is the evidence for those two parts. The
tap-to-open gap is independently shown by the code (Decision Drivers).

## Decision Drivers

* `lib/screens/collection_list_screen.dart` -- `ListView.builder` with
  `itemCount: _filtered.length + 3` (distribution card, filter bar, count
  line, then rows); each row's `ListTile.onTap` pushes
  `ItemDetailScreen(database, items: _filtered, initialIndex: index - 3)`.
  Read directly.
* `lib/screens/value_trend_screen.dart` -- rows are a `for (final item in
  filtered)` loop of `Padding > Row` under the chart, built eagerly, with no
  gesture handler. Read directly.
* `lib/screens/best_returns_screen.dart` -- a `DataTable` of five columns
  (Name, Return, Paid, Value, Days) with header-tap `_sortBy`; the sort
  compare uses `?? 0` for `paidPerUnit`/`valuePerUnit`, so a missing price
  ties with a real zero. The Return cell is the percent text plus a small
  bar whose width is `r.percent.abs() / maxPercent` over the displayed rows.
  No `onSelectChanged` or tap. Read directly.
* `lib/collection_search.dart` -- `SearchField` already lists value, paid,
  valuePerUnit, paidPerUnit, quantity, daysHeld, rarity, gradeType, setName,
  returnAnnual, returnBase with numeric and text extractors; its comment
  forbids renaming members because persisted clauses store `field.name`.
  `_numericFieldValue` is private; `textFieldValue` is public.
* `lib/database/database.dart:31` -- `extra` is a nullable free-text
  column on `CollectionItems`; Collection shows it as the row subtitle
  today. It is not a `SearchField` member.
* `lib/database/database.dart` `watchAllItems()` is `select(collectionItems)
  .watch()` with no `orderBy`, so Collection's and Value trend's current
  order is unspecified (storage order). Each screen's initial sort key is
  therefore a new explicit choice, not a preserved one.
* `lib/widgets/search_filter_bar.dart` -- state persisted as JSON under
  `${prefsKeyPrefix}_search`/`_clauses`/`_presets` via `shared_preferences`;
  the precedent for a per-screen persisted column list.
* `lib/screens/collection_list_screen.dart` `collectionDistribution()` --
  its doc comment records that REQ-032 already reuses it for a whole-list
  value total; it is a pure function but lives in a screen file.
* `ReorderableListView` -- present in the Flutter SDK
  (`packages/flutter/lib/src/material/reorderable_list.dart`, verified in
  the local SDK); zero uses in `lib/`. No new dependency.
* ADR-04 -- Collection's list-plus-`ItemDetailScreen` (with `PageView`
  next/prev) is the established browse-then-open pattern; this ADR extends
  that pattern to the other two tabs rather than inventing a new one.
* ADR-16 chose the `DataTable` because it "surfaces every number inline".
  ADR-16 is already `Superseded` by ADR-19 for its filter-input half; its
  `DataTable` rendering and CAGR ranking were left standing, and this ADR
  reverses the rendering half. ADR-21 recorded the divergence as
  out of its scope.

## Considered Options

* Option 1: shared row + shared controls strip + pure helpers. One tappable
  row widget used by all three screens; a controls strip (count, matching
  value, percent of whole collection, sort key, asc/desc toggle, columns
  button); pure helpers for sort (nulls last in both directions) and cell
  formatting; a columns dialog (`ReorderableListView` + checkbox per field)
  persisted per screen as a JSON list of field ids. Sort and column keys are
  the `SearchField` members plus two picker-owned text keys, Name
  (`item.name`) and Extra (`item.extra`, the free-text column above); both
  are stored by string id under the same never-rename rule. The row's cell
  formatter renders the `returnAnnual` field as percent text plus a bar
  sized `abs(percent) / max abs(percent)` over the displayed rows (the
  rule Best Returns uses today), so the bar survives wherever that column
  is chosen. Cell placement: the first chosen column is the row title, the second is
  the subtitle line, and the rest are trailing values stacked right-aligned
  in chosen order. Persisted ids that match no known field are skipped on
  load and an empty result falls back to the screen default; the sort key
  and direction persist per screen under the same prefs key prefix (an
  unknown or missing stored key falls back to the screen's initial value). Each screen keeps its
  own scroll host and lazy or eager building. Best Returns' `DataTable` is
  replaced by the shared row; its top-N stepper stays. A rejected
  sub-variant: a separate `SortField` enum with its own labels and
  extractors. It keeps filter and sort vocabularies independent but adds a
  second enum that must track the same fields, for no behavioural
  difference.
* Option 2: one shared scrolling list widget that owns the whole `ListView`
  (headers via slots, controls, rows), replacing each screen's own list.
  Gives one place to change, but forces Collection's lazy builder with three
  header items, Value trend's chart header and Best Returns' stepper into
  slot parameters. Feasible: `CustomScrollView` with `SliverToBoxAdapter`
  header slivers and `SliverList.builder` for rows are all present in the
  Flutter SDK (`widgets/scroll_view.dart`, `widgets/basic.dart` for
  `SliverToBoxAdapter`, `widgets/sliver.dart`; verified in the local SDK), so a lazy list with header slots is expressible; the
  cost is rewriting all three screens' scroll hosts onto slivers, and
  Value trend's eager rows would become lazy as a side effect.

## Decision Outcome

Chosen: **Option 1** (GATE B: Accept, 2026-10-14). The three tabs differ in their
headers and scroll hosts for real reasons (chart, distribution card, top-N
stepper), so the shared surface is the row, the strip and the helpers, not
the whole list. Reusing `SearchField` keeps one field vocabulary for filter,
sort and columns, and matches how `SearchFilterBar` already persists names.
The columns dialog stays in this ADR (operator-requested; re-asked after
the second GATE A, Jev keep 0.81, split 0.17, defer 0.02).

### Consequences

* Good, because every tab's item rows open `ItemDetailScreen` and share one
  sort and column mechanism, closing the ADR-19 and ADR-21 divergence.
* Good, because nulls-last removes Best Returns' missing-price-sorts-as-zero
  behaviour.
* Good, because the dialog uses a native widget and the persistence format
  copies an existing one; no new dependency.
* Bad, because Best Returns loses the aligned `DataTable` columns ADR-16 was
  accepted for; comparing many items at once becomes harder. Reverses the
  rendering half of ADR-16 that ADR-19 left standing (its CAGR ranking is
  unaffected). ADR-16's status is already `Superseded`; if accepted, add a
  one-line note there naming ADR-22 for the rendering half.
* Bad, because the strip's count and value use the filtered items on every
  screen, so Best Returns can show "50 matching" above 10 rows (top N by
  return) and counts items whose return cannot be computed. Kept
  deliberately: the strip describes the filter and the stepper describes
  the cutoff, and one basis on all three screens avoids a per-screen
  special case (Jev 0.61 over displayed-rows 0.39).
* Bad, because Value trend then shows two value numbers (the chart's
  dated-items total and the strip's all-filtered total); the headline is
  relabelled "Chart total" to keep them apart.
* Bad, because the bar cell is a new formatter branch the row has to carry,
  where Best Returns previously owned it inside its own table.
* Neutral, because changing the key resets direction to ascending, matching
  Best Returns today; each screen supplies its own initial key and
  direction as the first-launch and fallback value (Best Returns' sort was
  not persisted before, so it now survives restart; Jev 0.90).

### Option comparison (Jev score, 2026-10-14)

Each option scored 1 to 5 per dimension with Jev's `score` shape (5 best);
confidence is how peaked Jev's distribution is, so low values are loose
estimates. Unweighted mean: Option 1 2.89, Option 2 2.50.

| Dimension | Option 1 | Option 2 | Confidence (1 / 2) |
|---|---|---|---|
| Small diff and blast radius | 3.71 | 2.72 | 0.76 / 0.46 |
| Low regression risk | 3.69 | 2.05 | 0.75 / 0.05 |
| Testable and reviewable in slices | 3.62 | 2.48 | 0.68 / 0.40 |
| Per-screen differences | 3.17 | 2.51 | 0.59 / 0.47 |
| Runtime performance, large collection | 2.47 | 3.37 | 0.34 / 0.50 |
| Consistent across item-list tabs | 2.67 | 2.70 | 0.40 / 0.53 |
| Cost of adding a new item-list tab | 1.62 | 2.60 | 0.45 / 0.46 |
| Reversibility (cost of moving to the other) | 2.16 | 1.59 | 0.18 / 0.39 |

Caveats: scores are advice and loosely calibrated (nothing above 3.71; the
Option 2 regression row and the Option 1 reversibility row have confidence
under 0.2). Option 2's performance edge is not inherent: Value trend can
switch to a lazy builder on its own under Option 1. For a fourth item-list
tab, pairwise Jev preferred Option 2 (0.89); for a non-list screen it
preferred Option 1 (0.81). Moving Option 1 to Option 2 later is estimated at
about a day (slot widget plus three screen moves plus test fixes); the row,
strip, helpers, dialog and persisted keys carry over unchanged. Revisit
Option 2 when a fourth item-list tab is actually filed.

## References

`lib/screens/collection_list_screen.dart`; `lib/screens/value_trend_screen.dart`;
`lib/screens/best_returns_screen.dart`; `lib/collection_search.dart`;
`lib/database/database.dart`; `lib/widgets/search_filter_bar.dart`; ADR-04,
ADR-16, ADR-19, ADR-21.

## Mocks

Option 1 mockup: [`mockups/adr-22-option-1-shared-row-strip.html`](../mockups/adr-22-option-1-shared-row-strip.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-22-option-1-shared-row-strip.html)).

Option 2 mockup: [`mockups/adr-22-option-2-shared-scrolling-list.html`](../mockups/adr-22-option-2-shared-scrolling-list.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-22-option-2-shared-scrolling-list.html)).

The mocks were generated by a subagent and checked by GATE A for content
only; neither was opened in a browser by the author. GATE B accepted Option 1
without the author having rendered either mock.
