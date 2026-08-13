---
status: Accepted
date: 2026-08-13
deciders: dennislwm
---

**Notes:** loop: take -- GATE A's Reject was itself a false negative: the
verifier queried the raw JSON with the Dart column name `gradeType`
(camelCase), which is not a key in `ShinyExport-20260808.json` (`jq` on a
missing key returns `null`, misread as "always null"). The real JSON field
is `grade_type` (snake_case) and does hold `"PSA"`/`"Ungraded"` across all
323 rows, confirmed directly: `jq '[.[] | .grade_type] | unique'` ->
`["PSA","Ungraded"]`. Also confirmed end-to-end against the import path:
`lib/screens/collection_list_screen.dart:92` maps `row['grade_type']`
(raw JSON) directly to the `gradeType` Dart column -- the derivation this
ADR proposes is grounded in the real pipeline, not just the raw file.
Decision Drivers below corrected to name the raw JSON field explicitly as
`grade_type` to remove the ambiguity that caused the false Reject.

# User wants to see their collection's composition split by category, not only a flat list, a value trend, or a per-item return ranking

## Context and Problem Statement

Holovault has three tabs (ADR-15): a flat item list (Collection), a
cumulative value trend over time (ADR-12/`ValueTrendScreen`), and a
per-item annualized-return ranking (ADR-16/`BestReturnsScreen`). None of
these answer "how is my collection split across sealed products, graded
cards, and ungraded cards" -- the flat list has no aggregation at all, the
trend aggregates a single running total, and the ranking sorts individual
items. There is no category-composition breakdown anywhere in the app
(confirmed: `lib/screens/` has no widget or screen computing a category
split; `Requirements.md` REQ-001 through REQ-028 has no matching REQ).

This candidate came from a human-supplied `RESEARCH:` brief in the loop
inbox, not a reframed pyholofoil ADR -- pyholofoil (SQLite/Datasette) has
no equivalent saved-query mechanism for this split. The brief instead cited
a real UI precedent already saved in this wiki:
`reference/shiny/collection-list.png`, a "Collection Distribution" card
positioned directly above the item list, showing three rows (Sealed
Products, Graded Cards, Ungraded Cards) each with a $ amount and % on one
line and a proportional bar underneath.

## Decision Drivers

* `lib/database/database.dart:35` (`rarity`, nullable `TextColumn`) and
  `:43` (`gradeType`, nullable `TextColumn`) -- both real, already-persisted
  columns, verified directly against the schema. No migration needed.
* `13pyholofoil/input/ShinyExport-20260808.json`, queried with `jq` across
  all 323 rows -- the raw JSON field `grade_type` (snake_case; maps to the
  Dart `gradeType` column via `lib/screens/collection_list_screen.dart:92`)
  takes only two real values, `"PSA"` and `"Ungraded"`; `rarity` takes the
  literal value `"Sealed"` for sealed products. Category derivation
  confirmed against real data: `rarity == 'Sealed'` -> Sealed; else
  `gradeType == 'Ungraded'` -> Ungraded; else -> Graded.
* `decisions/adr-12-collection-value-trend-visualization.md`,
  `decisions/adr-15-persistent-tab-navigation.md`,
  `decisions/adr-16-annualized-return-ranking.md` -- all read in full: no
  overlap. ADR-12 closes a trend-over-time gap, ADR-15 a tab-shell
  mechanism gap, ADR-16 a per-item ranking gap. None compute or display a
  category-composition split.
* ADR-16's Decision Drivers (this same wiki) already record a real
  feasibility limit relevant here: `fl_chart`'s per-item content is capped
  at a single fixed-width axis-tick slot shared across every bar, real
  enough for a short label, not a multi-line amount+percent block per row
  without collision at realistic category counts -- a chart-only mechanism
  is not considered below for this reason, consistent with that prior
  finding.
* `reference/shiny/collection-list.png` and `collection-list.md` -- a
  "Collection Distribution" card already documents this exact concept
  (label + $ amount + % inline, bar underneath, positioned above the item
  list) as real prior art from a comparable app in the same domain.
* https://api.flutter.dev/flutter/material/LinearProgressIndicator-class.html
  -- verified via fetch: native Material widget, supports a determinate
  `value` (0.0-1.0) for a proportional bar. Zero new dependency; inline
  label/amount/percent placement around the bar is hand-composed in a
  `Row`.
* https://pub.dev/packages/percent_indicator -- verified via fetch:
  pub.dev package, 140 pub points, verified publisher, 2.78k likes, 723k
  downloads. `LinearPercentIndicator`/`CircularPercentIndicator` accept
  `center`/`leading`/`trailing` widget slots, composing label + bar/ring +
  percent text in one widget rather than a hand-assembled `Row`. Not
  currently a `pubspec.yaml` dependency.

## Considered Options

* Option 1: stacked rows using native `LinearProgressIndicator` -- three
  full-width rows (Sealed/Graded/Ungraded), each showing category label + $
  amount + % on one line with a determinate progress bar directly
  underneath, matching the Shiny reference layout exactly. Zero new
  dependency; label/amount/percent `Row` composed by hand around the
  built-in bar widget.
* Option 2: side-by-side tiles using the `percent_indicator` package --
  three tiles in a row, each a `CircularPercentIndicator` ring with the
  percent centered inside it, category label and $ amount below. A
  genuinely different scan pattern from Option 1 (compare three categories
  at a glance across a row, not top-to-bottom), and the widget composes
  label/ring/percent as one unit instead of a hand-assembled layout -- at
  the cost of one new dependency not yet in `pubspec.yaml`.

## Decision Outcome

Option 1 (stacked rows, native `LinearProgressIndicator`) -- Accepted at
GATE B by the operator, 2026-08-13.

### Consequences

* Good (Option 1), because it needs no new dependency and matches the
  Shiny reference's exact layout, which is real prior art for this concept
  in the same problem domain.
* Good (Option 2), because `percent_indicator`'s built-in slots avoid
  hand-composing the label/bar/percent `Row` Option 1 needs, and a
  side-by-side layout reads as a direct three-way comparison rather than a
  vertical scan.
* Bad (Option 1), because the label+amount+percent `Row` above the bar is
  hand-assembled layout, not a single widget's built-in composition.
* Bad (Option 2), because it adds a new pub.dev dependency for a widget
  whose core visual (a labeled ring/bar with inline percent) a native
  `LinearProgressIndicator` can already produce.
* Neutral, because both options read from the same two real columns
  (`rarity`, `gradeType`) and the same derivation rule -- only the widget
  mechanism and layout differ, and either can be swapped for the other
  later without touching the category-derivation logic.

## References

`lib/database/database.dart`; `13pyholofoil/input/ShinyExport-20260808.json`;
`reference/shiny/collection-list.png`; `reference/shiny/collection-list.md`;
[LinearProgressIndicator on api.flutter.dev](https://api.flutter.dev/flutter/material/LinearProgressIndicator-class.html);
[percent_indicator on pub.dev](https://pub.dev/packages/percent_indicator).

Option 1 mockup: [`mockups/adr-17-option-1-stacked-linearprogress.html`](../mockups/adr-17-option-1-stacked-linearprogress.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-17-option-1-stacked-linearprogress.html)).

Option 2 mockup: [`mockups/adr-17-option-2-percentindicator-tiles.html`](../mockups/adr-17-option-2-percentindicator-tiles.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-17-option-2-percentindicator-tiles.html)).

## Gate A Findings

Permission prompts: none — all reads/greps/jq calls used already-tracked files and directories covered by this session's operations.

Verdict: **Reject**

Findings (worst first):

1. BLOCKING — Decision Drivers cite a claim about `13pyholofoil/input/ShinyExport-20260808.json` that is false, and both mockups (and the Decision Outcome numbers baked into them) depend on that false claim. The ADR states (lines 37-40): "`gradeType` takes only two real values, `\"PSA\"` and `\"Ungraded\"`. Category derivation confirmed against real data ... `rarity == 'Sealed'` -> Sealed; else `gradeType == 'Ungraded'` -> Ungraded; else -> Graded."

   Verified against the actual file: `jq '[.[] | .gradeType] | unique' 13pyholofoil/input/ShinyExport-20260808.json` returns `[null]` — across all 323 rows, and also across just rows 1-60 (the range the ADR claims to have checked). `gradeType` is never `"PSA"` or `"Ungraded"` anywhere in the dataset; it is always `null`.

   This means the derivation rule as written cannot ever classify anything as "Ungraded" (the `gradeType == 'Ungraded'` branch never fires against real data), so every non-Sealed item collapses into "Graded" — there is no real three-way split. Both mockups nonetheless render a 51%/44%/5% Sealed/Graded/Ungraded split (`mockups/adr-17-option-1-stacked-linearprogress.html:257-268`, `mockups/adr-17-option-2-percentindicator-tiles.html:265-286`), which is not producible from the cited data source. This is exactly the class of error CLAUDE.md's ADR-format section forbids: "Any claim about cited code's API, input/output contract, capability, or shape ... must be verified against its actual documentation or source before it is written into an ADR's Decision Drivers ... never asserted." The claim was written as verified fact ("Category derivation confirmed against real data, not assumed") but is directly contradicted by the source file. The whole premise of a three-category breakdown (Sealed/Graded/Ungraded) is unsupported by the actual schema's current data — this is a rung-1 evidence failure (ponytail): the decision as framed does not need to exist in this form, because the data it claims to split on doesn't contain the values it claims.

2. Non-blocking, downstream of #1 — because the category-derivation logic is broken, Option 1 vs Option 2's Consequences ("only the widget mechanism and layout differ, and either can be swapped for the other later without touching the category-derivation logic") inherit the same defect; fixing the drivers will require re-deriving the split logic (e.g. treating all non-Sealed rows as one bucket, or sourcing "graded" from a different real column such as `gradeSubtype`), which may change the number of categories from three to two and would invalidate both mockups' three-row/three-tile layouts.

Remaining checks (given #1 is already fatal, reported for completeness):

- Anti-Practices: no Dummy alternative (both options are real Dart/Flutter mechanisms), no Sprint-or-rush (two genuine options, no status-quo option listed), title framed as user problem not implementation — Definition of Done format itself is otherwise satisfied.
- Mechanism-scope check: not applicable — no class-level scope claim with a hardcoded single-instance trigger.
- Precedent/reframe check: not a pyholofoil-derived ADR by the ADR's own text ("not a reframed pyholofoil ADR"); no Dummy-alternative risk from that path.
- Placement ladder: correctly an ADR — two genuine options, real trade-off (dependency vs. layout), not a Conventions.md row or Deferred.md entry.
- Mockup check: `Mockup: Option 1 -- mockups/adr-17-option-1-stacked-linearprogress.html, exists` / `Mockup: Option 2 -- mockups/adr-17-option-2-percentindicator-tiles.html, exists`.
- Feasibility check: `Feasibility: LinearProgressIndicator renders the mock's layout as shown` (determinate `value` bar with label/amount/percent in a hand-composed `Row` above it is within native widget capability) / `Feasibility: CircularPercentIndicator renders the mock's layout as shown` (center-slot percent text with label/amount below is within the package's documented `center`/footer composition) — both true only for the visual mechanism, independent of finding #1's data defect.
- Invariants: none broken (verified against `Implementation.md`'s six current invariants — none concern category/composition derivation).
- Deferred certainty test: not applicable, no Deferred claim in this ADR.

Files reviewed: `/Users/dennislwm/fx-git-pull/16holovault.wiki/decisions/adr-17-collection-composition-breakdown.md`, `/Users/dennislwm/fx-git-pull/16holovault.wiki/Implementation.md`, `/Users/dennislwm/fx-git-pull/16holovault.wiki/mockups/adr-17-option-1-stacked-linearprogress.html`, `/Users/dennislwm/fx-git-pull/16holovault.wiki/mockups/adr-17-option-2-percentindicator-tiles.html`, `/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart`, `/Users/dennislwm/fx-git-pull/13pyholofoil/input/ShinyExport-20260808.json`.

## Gate A Findings (re-run, fresh budget)

All citations verify. Both mockups match the corrected three-category derivation (Sealed via `rarity`, Ungraded/Graded via `grade_type`), which now produces a real three-way split (123/64/136 rows across the 323).

Permission prompts: none — all reads/greps/jq calls used already-tracked files and directories covered by this session's operations.

Verdict: **Pass**

Findings:

1. Non-blocking — the correction is verified accurate. `jq '[.[] | .grade_type] | unique' 13pyholofoil/input/ShinyExport-20260808.json` returns `["PSA","Ungraded"]` across all 323 rows (confirmed directly). `lib/screens/collection_list_screen.dart:92` does map raw `row['grade_type']` to the Dart `gradeType` companion field, confirmed by direct read. The prior Reject's `.gradeType` (camelCase) query against raw JSON was indeed a verification error (missing key returns `null`); the corrected `.grade_type` (snake_case) query is the right one against this JSON shape, and this ADR's Decision Drivers now name the raw-JSON field explicitly, closing that gap.

2. Non-blocking — `rarity == 'Sealed'` is confirmed as a real, present value (123 of 323 rows; 22 total distinct rarity values including `"Sealed"`). The three-way derivation (`rarity=='Sealed'` -> Sealed; else `grade_type=='Ungraded'` -> Ungraded; else -> Graded) now produces a genuine non-degenerate split: 123 Sealed, 64 Ungraded, 136 Graded — all three branches fire against real data, unlike the prior Reject's finding that Graded absorbed everything.

3. Anti-Practices: no Dummy alternative (both options are real, verified Dart/Flutter mechanisms — native `LinearProgressIndicator` and the real `percent_indicator` pub.dev package with verified stats). No Sprint-or-rush: two genuine mechanisms, no status-quo option listed as a numbered Considered Option. Title framed as user problem, not implementation. Definition of Done format otherwise satisfied.

4. Mechanism-scope check: not applicable, no class-level generality claim with a hardcoded single-instance trigger.

5. Precedent/reframe check: not a pyholofoil-derived ADR by the ADR's own Notes and Context text — no Dummy-alternative risk from that path.

6. Placement ladder: correctly an ADR — two genuine options with a real trade-off, not a Conventions.md row or Deferred.md entry.

7. Mockup check: `Mockup: Option 1 -- mockups/adr-17-option-1-stacked-linearprogress.html, exists` / `Mockup: Option 2 -- mockups/adr-17-option-2-percentindicator-tiles.html, exists`.

8. Feasibility check: `Feasibility: LinearProgressIndicator renders the mock's layout as shown` / `Feasibility: CircularPercentIndicator renders the mock's layout as shown`.

9. Invariants: none broken (checked against `Implementation.md`'s five current invariants — none concern category/composition derivation, and this ADR proposes no new persistence or filter-selection mechanism).

10. Deferred certainty test: not applicable, no Deferred claim in this ADR.
