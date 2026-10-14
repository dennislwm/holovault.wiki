---
status: Superseded
date: 2026-08-13
deciders: dennislwm
---

**Superseded by [ADR-19](adr-19-unify-filter-input-across-tabs.md)**, 2026-08-14: the `_filterDropdown`+`FilterChip` mechanism plus `_minPaid`/`_maxValue`/`_minDays` params this ADR chose is replaced by the shared search-bar + clause-builder mechanism (ADR-19, Option 1). This ADR's CAGR ranking/`limit` truncation is unaffected -- only the filter-input layer is superseded.

**Rendering half to be reversed by [ADR-22](adr-22-shared-item-list.md)** (Approved 2026-10-14, Option 1; takes effect when REQ-042 is implemented): the `DataTable` rendering this ADR chose is replaced by the shared item row. The CAGR ranking is unaffected.

# User wants to see which collection items delivered the best annualized return, not only a cumulative value trend with no way to identify top performers

## Context and Problem Statement

ADR-12/REQ-015 added `ValueTrendScreen`, showing one cumulative running
total (`valueTotal`, plus `paidTotal` since REQ-020) over time -- it
answers "how has my collection's total value moved," never "which specific
item performed best." There is no ranking, no per-item return calculation,
and no way to sort or filter for top/bottom performers anywhere in the app
(confirmed: `lib/screens/value_trend_screen.dart` only ever aggregates,
never ranks).

Reframed from `13pyholofoil`'s real operator usage: three saved SQL
queries in `../13pyholofoil/data/products.db`'s `saved_queries` table
(`annualized-return-psa-graded`, `annualized-return-raw-singles`,
`annualized-return-sealed`, verified directly via `sqlite3`), all one CAGR
formula -- `(value_per_unit/paid_per_unit)^(365/days_held) - 1` -- ranking
items by return, differing only in a category `WHERE` filter. That
three-way split exists because Datasette's saved queries have no filter UI
of their own (pyholofoil ADR-07, which introduced the underlying
`datasette-saved-queries` plugin, is already reframed into holovault's
ADR-12) -- not a real product requirement to carry over. Holovault already
has a reusable filter UI (`_filterDropdown` + `FilterChip`, ADR-12) that
covers the same category splits (Set/Rarity/Grade type/Exclude sealed), so
this ADR reframes the three hardcoded queries into one screen using that
existing filter mechanism.

## Decision Drivers

* `lib/screens/value_trend_screen.dart` -- read directly: aggregates only,
  no per-item ranking anywhere.
* `13pyholofoil/data/products.db`'s `saved_queries` table, read via
  `sqlite3` -- three real queries confirmed verbatim, one CAGR formula,
  four bind params each (`:min_paid`, `:max_value`, `:min_days`, `:limit`).
  Both options below expose these as numeric input widgets on screen,
  persisted the same way `ValueTrendScreen` already persists its filter
  selections (`shared_preferences`, ADR-12's `_saveFilter`/
  `_loadPersistedFilter`) -- no new persistence mechanism, same file
  pattern extended to four more keys. Widget choice, reactivity, and
  performance per param -- same for both options, not a per-option
  tradeoff:
  - `min_paid`/`max_value` (open-ended currency amounts, need a decimal):
    `TextField` + `keyboardType: TextInputType.number` +
    `inputFormatters` restricting to digits/decimal point. Recomputes on
    `onSubmitted`/`onEditingComplete` (keyboard "Done" or blur), not
    `onChanged` -- `onChanged` fires per keystroke, so typing "180" would
    fire on "1" and "18" first, recomputing against wrong intermediate
    values (or crashing on an empty/partial parse mid-type). Recommended
    because it is the only path that avoids parsing garbage while the
    user is still typing, not because per-recompute cost is high.
  - `min_days` (bounded ~0-365 range): `Slider`, recomputing on
    `onChangeEnd` (fires once, on release), not `onChanged` (fires
    continuously per pixel dragged). Recommended because a slider gives a
    visual sense of position within a known bound, and `onChangeEnd`
    avoids recomputing on every pixel of drag.
  - `limit` (small bounded count, e.g. 1-20): `Stepper`/`+`-`-` buttons,
    recomputing on `onChanged` directly -- each tap is already one
    discrete, deliberate step, so no debouncing is needed the way
    continuous drag or per-keystroke typing does.
  - Performance: CAGR + sort over a personal collection (hundreds of
    items, not millions) is cheap to recompute on every trigger regardless
    of widget -- the event-choice reasoning above is about correctness
    (no garbage-value flicker) and avoiding pointless extra recomputes,
    not about the recompute itself being expensive.
* `13pyholofoil/data/products.db` -- ran the CAGR query directly: top
  result is a 14-day hold showing a 14,901,897,175% annualized return
  (`Slowpoke & Psyduck-GX`, verified, not invented) -- the raw CAGR formula
  produces implausible numbers for short holding periods. The screen's
  default `min_days` should not be 0; left as a UX/default-value choice
  for whichever option is accepted, not a blocker.
* `lib/database/database.dart:36-41,50` -- `quantity`, `valueTotal`,
  `valuePerUnit`, `paidTotal`, `paidPerUnit`, `dateAdded` all already exist
  as real, typed (`RealColumn`/`DateTimeColumn`) columns. No schema change
  needed; per-unit values need no deriving from totals/quantity.
* `lib/main.dart:41-70` -- `HolovaultShell` (ADR-15) is a 2-child
  `IndexedStack` + `BottomNavigationBar`; a third tab is a small additive
  change to an already-built shell, not a new navigation mechanism.
* `lib/screens/value_trend_screen.dart:86-112` -- the `_filterDropdown` +
  `FilterChip` pattern (Set/Rarity/Grade type/Exclude sealed) already
  exists and is directly reusable, confirming the "one screen, not three"
  reframe is grounded in real code.
* `Requirements.md`/`Deferred.md`/`decisions/` -- checked directly, no
  REQ, deferred entry, or ADR mentions annualized return, CAGR, ranking,
  or leaderboard. No overlap with ADR-12 (aggregate trend only, no
  per-item ranking) or ADR-15 (tab-shell mechanism only, extended here by
  one more tab, not duplicated).
* `reference/shiny/` -- grepped for "leaderboard/ranked/top mover/best
  return/annualized": zero matches. No Shiny reference exists for this
  feature; proceeding without section (d)'s UI/UX check per the loop's own
  supplementary-source rule.
* https://api.flutter.dev/flutter/material/DataTable-class.html --
  verified via fetch: native `DataTable` supports `sortColumnIndex`/
  `sortAscending` for column-sorted ranking. Zero new dependency.
* `/opt/homebrew/share/flutter/packages/flutter/lib/src/material/data_table.dart:321`
  -- `DataCell.child` is a plain `Widget`, verified directly against the
  installed Flutter SDK source, not asserted from familiarity. A cell can
  hold any layout (e.g. a small proportional-width bar next to its
  percent text) with no fixed-slot constraint -- unlike an axis-tick
  title widget (see the `fl_chart` finding below), a `DataCell` imposes
  no shared per-tick space budget shared across rows.
* https://pub.dev/documentation/fl_chart/latest/fl_chart/BarChartData-class.html
  -- verified via fetch: `BarChartData` supports `rotationQuarterTurns`
  (horizontal bar orientation) for a leaderboard-style visual ranking.
  `fl_chart` is already an installed dependency (ADR-12) -- no new
  package. Feasibility caveat, discovered during a since-reverted
  implementation attempt: `fl_chart`'s per-item content is limited to its
  axis-tick title-widget API (`SideTitles.getTitlesWidget`), a single
  fixed-width slot shared across every bar -- real enough to hold a short
  item name, not a multi-line paid/value/days sub-block without
  colliding with neighboring bars at realistic item counts. This ADR's
  original Option 2 assumed a sub-label was "the same handful of `Text`
  widgets Option 1 already uses" -- that assumption did not hold once
  checked against the API's real per-tick space, corrected here per this
  wiki's GATE A mock-feasibility rule (added after this ADR's first
  Accept/revert cycle).
* Note, not a defect: pyholofoil's saved queries guard against
  TEXT-typed `paid_per_unit`/`value_per_unit` (`!= ''`/`!= 'Unavailable'`
  checks) because its `products` table stores those as TEXT. Holovault's
  columns are already typed `REAL`, and REQ-012's import-time coercion
  already resolves the `"Unavailable"` sentinel to `null` before it
  reaches the database -- a Flutter CAGR computation needs a null-check
  only, a real simplification versus pyholofoil's SQL.

## Considered Options

* Option 1: sortable ranked `DataTable` with an inline bar-length column
  -- native Flutter widget (`sortColumnIndex`/`sortAscending`), zero new
  dependency. Rows show product name, set, paid/value per unit, days
  held, and a "Return" column combining a proportional-width bar with its
  percent text in one `DataCell` (verified: `DataCell.child` is a plain
  `Widget`, no fixed-slot constraint), sorted descending by default with
  tap-to-resort on any column. Gets the bar-length "at a glance" ranking
  Option 2 was chasing AND every number inline, since a table cell has no
  per-tick space budget to collide against. Familiar, information-dense,
  but a wide table compresses awkwardly on a narrow phone screen -- some
  columns would need truncation or horizontal scroll.
* Option 2: `fl_chart` horizontal `BarChartData` leaderboard -- reuses the
  dependency ADR-12 already installed, no new package. Each bar represents
  one item, length proportional to annualized return %, ranked top to
  bottom. Visually scannable at a glance (a real "top movers" pattern),
  but paid/value/days can't be shown inline per bar -- `fl_chart`'s
  per-item content is limited to a single fixed-width axis-tick slot
  shared across every bar (see the Decision Drivers feasibility note),
  enough for a short item name, not a multi-line sub-block. Those numbers
  would need a separate list below the chart, or a tap-to-reveal tooltip
  (`BarTouchData`, real but hides the numbers behind an interaction).

## Decision Outcome

Option 1 (sortable `DataTable` with an inline bar-length column) --
Accepted at GATE B by the operator, 2026-08-13.

### Consequences

* Good (Option 1), because a table surfaces every number (paid, value,
  days, %) inline with no extra tap, useful when comparing many items at
  once, and the added bar column gives the same bar-length "at a glance"
  read Option 2 offers -- a `DataCell` has no per-tick space constraint,
  so this option doesn't have to trade one for the other.
* Good (Option 2), because a bar-length ranking is scannable at a glance
  the way a real "top movers" list is, and reuses `fl_chart` -- no new
  dependency, matching this wiki's native/already-installed-first Design
  consultations rule as closely as Option 1 does.
* Bad (Option 1), because a 7-column table on a narrow phone forces either
  truncated labels or horizontal scrolling.
* Bad (Option 2), because paid/value/days can't be shown inline per bar
  at all (not just "two lines instead of one" -- a real API-space limit,
  see Decision Drivers), only a name -- the numbers need a separate list
  below the chart or a tap-hidden tooltip, either way a materially weaker
  read than Option 1's single-glance rows.
* Neutral, because both options are additive to the existing `ValueTrendScreen`
  filter mechanism and the ADR-15 tab shell -- neither forecloses the
  other; a future ADR could add the second as a view-mode toggle on the
  same screen if evidenced as needed.

## References

`lib/screens/value_trend_screen.dart`; `lib/database/database.dart`;
`lib/main.dart`; `13pyholofoil/data/products.db` (`saved_queries` table);
[DataTable on api.flutter.dev](https://api.flutter.dev/flutter/material/DataTable-class.html);
[BarChartData on pub.dev](https://pub.dev/documentation/fl_chart/latest/fl_chart/BarChartData-class.html).

Option 1 mockup: [`mockups/adr-16-option-1-datatable-ranked.html`](../mockups/adr-16-option-1-datatable-ranked.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-16-option-1-datatable-ranked.html)).

Option 2 mockup: [`mockups/adr-16-option-2-barchart-leaderboard.html`](../mockups/adr-16-option-2-barchart-leaderboard.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-16-option-2-barchart-leaderboard.html)).
