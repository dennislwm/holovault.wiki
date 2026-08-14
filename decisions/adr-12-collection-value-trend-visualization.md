---
status: Superseded
date: 2026-08-06
deciders: dennislwm
---

**Superseded by [ADR-19](adr-19-unify-filter-input-across-tabs.md)**, 2026-08-14: the `_filterDropdown`+`FilterChip` filter-input mechanism this ADR chose is replaced by the shared search-bar + clause-builder mechanism (ADR-19, Option 1). This ADR's chart-rendering decision is unaffected -- only the filter-input layer is superseded.

# User wants to see their collection's value trend over time instead of only browsing a flat list

## Context and Problem Statement

ADR-04 chose a reactive list (`ListView.builder`+`StreamBuilder`) as the
only way to view a collection -- browse row by row, edit via a detail
screen. There is no search, filter, saved-query, or visualization surface
anywhere in `collection_list_screen.dart` (confirmed: no `TextField`,
`search`, or `filter` reference in the file). Seeing how the collection's
total value has moved since items were added currently means reading
`valueTotal`/`dateAdded` row by row -- both real, typed columns since
REQ-006 (ADR-09), not hypothetical fields.

Reframed from `13pyholofoil.wiki`'s Accepted ADR-07 ("User wants to reuse
exploration queries and see visual trends instead of re-writing SQL and
eyeballing rows every session"), which named this a category-tier gap and
closed it with two composed pieces: `datasette-plot` (visualize a trend)
and `datasette-saved-queries` (persist a repeated filter). Holovault's
starting point is narrower than pyholofoil's was: pyholofoil already had
Datasette's own ad-hoc SQL query interface before ADR-07, so
"saved-queries" only added persistence to an existing capability.
Holovault has no filter/search UI at all -- there is nothing yet to save.
Mirroring pyholofoil's "both pieces together" here would mean building a
net-new filter feature first, not just persisting one, a materially bigger
and currently unevidenced scope. This ADR is deliberately narrowed to the
piece that maps cleanly: visualizing a trend against data the app already
has.

## Decision Drivers

* `lib/screens/collection_list_screen.dart` -- read directly: no filter,
  search, or chart surface exists; confirmed via grep (`TextField`,
  `search`, `filter` all zero matches).
* `lib/database/database.dart:20,33` -- `valueTotal` (`RealColumn`,
  nullable) and `dateAdded` (`DateTimeColumn`, nullable) are real,
  already-persisted columns (REQ-006/ADR-09) -- the trend axis this ADR
  would chart already exists, nothing new to add to the schema.
* `13pyholofoil.wiki/decisions/adr-07-explore-stage-productivity-plugins.md`
  (Accepted, 2026-07-24) -- closest precedent, but its "both pieces"
  outcome assumed an existing ad-hoc query UI to persist. That assumption
  does not hold for holovault (see Context above) -- deliberately not
  mirrored 1:1.
* https://pub.dev/packages/fl_chart -- verified via WebFetch: v1.2.0,
  published ~4 months before this proposal, verified publisher
  (flchart.dev), 7.18k likes, 150 pub points, 1.64M downloads. Supports
  line/bar/pie/scatter/radar/candlestick charts natively in Flutter --
  the direct Dart equivalent of Datasette's `datasette-plot` (Observable
  Plot marks via GUI).
* `pubspec.yaml:9-18` -- confirmed no charting package is a dependency
  today. The gap is real, not hypothetical.

## Considered Options

* Option 1: `fl_chart` only -- add a line chart screen plotting
  `valueTotal` against `dateAdded` across the existing collection, reading
  `database.watchAllItems()` (already reactive, ADR-04) with no new
  persistence layer. Closes the "eyeballing rows" half of the reframed
  problem using data the app already has; does not address filtering or
  saved queries, since neither exists yet to extend.
* Option 2: `fl_chart` + a new minimal filter UI + `shared_preferences`
  (pub.dev, official Flutter-team package, Flutter Favorite) to persist
  the last-used filter -- mirrors pyholofoil's "both pieces together"
  outcome exactly. Bundles a net-new filter feature (not just persistence
  of an existing one) into the same ADR as visualization, with no operator
  report yet that filtering is needed at holovault's current data volume.
* Option 3: Status quo -- no chart, no filter. Rejected as the option
  being challenged, kept for completeness.

## Decision Outcome

Option 2 (`fl_chart` + filter + `shared_preferences`) -- Accepted at GATE B
by the operator, 2026-08-10, despite this record's own Consequences below
leaning Option 1. Human judgment at GATE B stands even when it differs
from the record's own evidence-weighted lean.

### Consequences

* Good (Option 1), because it closes a real, evidenced gap (no way to see
  a value trend) using columns the app already persists, with one new
  already-installed-tier dependency and no new UI surface beyond one
  screen.
* Good (Option 1), because it does not invent a filter feature nobody has
  asked for yet -- ponytail rung 1 (does this need to exist at all)
  applies directly to Option 2's filter half, which has no lived-use
  evidence the way pyholofoil's ADR-07 had (operator actually used
  `make explore` and found it too basic).
* Bad (Option 1), because it leaves the "rewrite the same filter every
  session" pain pyholofoil named entirely unaddressed -- a real gap only
  once holovault has a filter UI to persist in the first place.
* Neutral, because Option 2 remains available as a future ADR once a
  filter feature exists and is itself evidenced as needed -- this ADR
  does not foreclose it, only declines to build it speculatively now.

## References

`13pyholofoil.wiki/decisions/adr-07-explore-stage-productivity-plugins.md`;
`lib/database/database.dart`; `lib/screens/collection_list_screen.dart`;
[fl_chart on pub.dev](https://pub.dev/packages/fl_chart).

Option 1 mockup: [`mockups/adr-12-option-1-chart-only.html`](../mockups/adr-12-option-1-chart-only.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-12-option-1-chart-only.html)).

Option 2 mockup: [`mockups/adr-12-option-2-chart-filter.html`](../mockups/adr-12-option-2-chart-filter.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-12-option-2-chart-filter.html)).
