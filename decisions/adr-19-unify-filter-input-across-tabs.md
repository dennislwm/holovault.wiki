---
status: Accepted
date: 2026-08-13
deciders: dennislwm
---

**Notes:** loop: take -- drafted directly per operator instruction (not
via discovery), reviewed with ponytail twice (rejected a disguised-
status-quo Option 2, vetted the quick-clause-chips replacement, caught an
unsubstantiated `jsonEncode` claim, now fixed). GATE A: Pass. GATE B:
Accept -- Option 1, 2026-08-14. GATE C: Pass, REQ-034 implemented, see
loop-work@8ac47af.

# User wants the same filter interface everywhere in the app, not a different input mechanism on every tab for equivalent criteria

## Context and Problem Statement

Holovault's three tabs each invented their own filter input independently:
`ValueTrendScreen` (ADR-12) and `BestReturnsScreen` (ADR-16) both use a
hand-duplicated fixed-dropdown mechanism (`_filterSet`/`_filterRarity`/
`_filterGradeType`/`_filterExcludeSealed`, near-identical `_applyFilter`
predicates, near-identical `shared_preferences` persistence); Best Returns
additionally has four numeric params (`_minPaid`/`_maxValue`/`_minDays`/
`_limit`) via `TextField`/`Slider`/`Stepper` widgets. `CollectionListScreen`
(ADR-18) instead uses a free-text search bar plus an addable/removable
structured clause builder (field -> operator -> value), covering a wider
range of ad hoc criteria in one mechanism -- but that mechanism's state is
not persisted across app restart at all (confirmed: no
`shared_preferences` reference anywhere in `collection_list_screen.dart`),
unlike the other two screens' filters, which do survive a restart. A user
moving between tabs meets three different interaction patterns, and one of
them (the widest-range one) has a real persistence gap the other two don't.

## Decision Drivers

* `lib/screens/value_trend_screen.dart:86-112` and
  `lib/screens/best_returns_screen.dart` -- both read directly: identical
  `_filterDropdown`/`_applyFilter`/persistence-key pattern, confirming the
  duplication is real, not assumed.
* `lib/collection_search.dart` -- `SearchField`/`SearchOperator`/
  `SearchClause`/`filterCollectionItems()`/`distinctValuesFor()` already
  cover every field either fixed-dropdown screen filters on: `SearchField
  .setName`/`.rarity`/`.gradeType` map onto ADR-12's Set/Rarity/Grade type
  dropdowns (`rarity != 'Sealed'` for Exclude sealed is already expressible
  as a `notEqual` clause); `SearchField.paid`/`.value`/`.daysHeld` map onto
  ADR-16's `min_paid`/`max_value`/`min_days` params.
* `lib/screens/collection_list_screen.dart:468` -- `_showAddClauseSheet` is
  currently a private top-level function scoped to this file; reuse by
  `ValueTrendScreen`/`BestReturnsScreen` requires making it (and
  `SearchField`'s field set) shared, not copy-pasted a third time.
* `grep -n "SharedPreferences" lib/screens/collection_list_screen.dart` --
  zero matches, confirming the search bar and clause list are pure
  in-memory `State`, never written to `shared_preferences`. Restart
  persistence is in scope for this ADR, not deferred, since replacing
  ADR-12/16's already-persisted filters with an unpersisted mechanism
  would be a real regression, not a lateral move.
* `dart:convert`'s `jsonEncode`/`jsonDecode` -- already imported and used
  in this codebase (`lib/screens/collection_list_screen.dart:1`,
  `parseImportFile`'s JSON-branch decode) -- zero new dependency, but
  `jsonEncode` only accepts primitives/`List`/`Map`, not a `SearchClause`
  object directly (it has `SearchField`/`SearchOperator` enum fields,
  which `jsonEncode` also can't serialize on their own). Each `SearchClause`
  needs an explicit `{'field': field.name, 'op': op.name, 'value': value}`
  map conversion (and the reverse `SearchField.values.byName(...)`/
  `SearchOperator.values.byName(...)` lookup on decode) before
  `jsonEncode`/`jsonDecode` apply -- a small, real conversion step, not
  something the two functions provide for free.
* No existing mechanism covers `BestReturnsScreen`'s `limit` (top-N
  truncation after ranking) or its CAGR computation
  (`lib/annualized_return.dart`'s `computeAnnualizedReturns`) --
  `local_query_filter`'s `QueryFilter` does support `limit`/
  `sortingFieldExtractor` (verified in ADR-18's Decision Drivers), but
  sorting requires a `Comparable Function(T model)` over the model itself;
  annualized return is a value computed externally per item, not a
  `CollectionItem` column, so `computeAnnualizedReturns`'s own filter/sort/
  truncate step is unaffected by this ADR either way -- only the *input*
  layer (which items are considered) is in scope, never the chart
  rendering (ADR-12) or the CAGR ranking (ADR-16).
* `Implementation.md` -- checked directly: no invariant currently
  concerns the fixed-dropdown filter mechanism's continued existence per
  se, but ADR-12's and ADR-16's own Decision Outcomes are the mechanisms
  this ADR proposes to replace -- both are named explicitly as superseded
  if either option below is accepted (see Decision Outcome).

## Considered Options

* Option 1: full replacement, no shortcuts -- remove `ValueTrendScreen`'s
  dropdown/chip filter and `BestReturnsScreen`'s dropdown+numeric-param
  filter entirely; both screens instead render the same search bar +
  clause builder pair `CollectionListScreen` already has, promoted to a
  shared widget, with the search term and clause list serialized to
  `shared_preferences` (via `jsonEncode`) so filters survive app restart,
  matching ADR-12/16's existing guarantee. `BestReturnsScreen`'s `limit`
  stays its own `Stepper` (post-rank truncation, not a filter criterion).
  Every existing filter capability stays reachable via clauses, but each
  now costs 3 taps (field -> operator -> value) instead of 1 (a dropdown
  selection or toggle) -- a real interaction-speed regression for the
  single-field selections both screens' current users already have.
* Option 2: full replacement + quick-clause chips -- same as Option 1 (no
  old dropdown/param widgets survive, one mechanism app-wide, same
  restart persistence), plus a row of pre-built tappable chips above the
  generic clause builder: one chip per real distinct value of `rarity`
  and `gradeType` currently present in the collection (generated via the
  already-existing `distinctValuesFor()`, not a hardcoded list, so it
  never goes stale as the collection changes), plus one fixed "Exclude
  sealed" chip (`rarity != 'Sealed'`) mirroring ADR-12's existing toggle.
  Numeric fields (Paid/Value/Days) get no chips -- continuous ranges
  aren't enumerable the way `rarity`/`gradeType` values are, so those stay
  generic-clause-only on both options. Tapping a chip auto-inserts the
  equivalent `SearchClause` in one tap, closing Option 1's interaction-
  speed regression for the fields it actually applies to, at the cost of
  one more UI element (the chip row) than Option 1 has.

## Decision Outcome

Chosen: **Option 1 -- full replacement, no shortcuts**. Simplest version of
"one mechanism everywhere"; the quick-clause-chip row Option 2 adds stays
available as a later, additive migration (chip row on top of the same
shared widget, no rearchitecture) if the interaction-speed regression
proves to matter in practice.

ADR-12's Decision Outcome (the `_filterDropdown`+`FilterChip` mechanism)
and ADR-16's Decision Outcome (the same mechanism plus `_minPaid`/
`_maxValue`/`_minDays` params) are both superseded -- see `Decisions.md`
and each ADR's own status, both flipped to `Superseded`.
`Implementation.md` updated to name the search+clause pair as the standing
filter-input mechanism.

### Consequences

* Good (Option 1), because it is the simplest version of "one mechanism
  everywhere" -- one widget, one code path, no second UI affordance to
  build or maintain.
* Good (Option 2), because it keeps the same "one mechanism everywhere"
  property while directly closing the interaction-speed regression Option
  1 accepts as a cost, for the two fields (`rarity`, `gradeType`) that
  most benefit from a one-tap shortcut.
* Bad (Option 1), because a single dropdown tap or chip toggle -- the most
  common real interaction on both existing screens -- becomes a 3-step
  sequential picker every time, a real speed cost for the majority use
  case, with nothing to mitigate it.
* Bad (Option 2), because it is more UI surface than Option 1 (a chip row
  in addition to the generic builder), and the chip set itself needs
  upkeep if the criteria for "which fields get chips" ever needs
  revisiting (e.g. if `setName` chips are wanted later, given real
  collections can have dozens of distinct set names, unlike the small,
  bounded `rarity`/`gradeType` value sets).
* Neutral, because both options leave `BestReturnsScreen`'s CAGR
  computation and `ValueTrendScreen`'s chart rendering completely
  untouched -- this ADR is scoped to the input layer only -- and both add
  the same restart-persistence guarantee neither screen's filter currently
  lacks nor gains relative to the other.

## References

`lib/screens/value_trend_screen.dart`; `lib/screens/best_returns_screen.dart`;
`lib/collection_search.dart`; `lib/screens/collection_list_screen.dart`;
`decisions/adr-12-collection-value-trend-visualization.md`;
`decisions/adr-16-annualized-return-ranking.md`;
`decisions/adr-18-ad-hoc-collection-search.md`.

Option 1 mockup: [`mockups/adr-19-option-1-full-replacement.html`](../mockups/adr-19-option-1-full-replacement.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-19-option-1-full-replacement.html)).

Option 2 mockup: [`mockups/adr-19-option-2-quick-clause-chips.html`](../mockups/adr-19-option-2-quick-clause-chips.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-19-option-2-quick-clause-chips.html)).

## Gate A Findings

Permission prompts: none.

**Verdict: Pass**

1. Duplication claim verified real -- `best_returns_screen.dart:23` even carries its own `// ponytail: duplicates ValueTrendScreen's _filterDropdown` comment.
2. `lib/collection_search.dart`'s `SearchField`/`SearchOperator`/`SearchClause`/`filterCollectionItems()`/`distinctValuesFor()` all exist exactly as claimed; field-mapping claim (text fields equal/notEqual only, numeric fields full operator set) holds.
3. `_showAddClauseSheet` confirmed private top-level function at the cited location.
4. Zero `SharedPreferences` matches in `collection_list_screen.dart` confirmed -- no-persistence claim accurate.
5. `jsonEncode`/`SearchClause` serialization claim correctly states the explicit map-conversion step is required, not a bare "just works" claim -- the earlier fix holds.
6. Both mocks exist and match their options' UI claims. `Mockup: Option 1 -- exists` / `Mockup: Option 2 -- exists`.
7. `Feasibility: Option 1 mechanism renders the mock's layout as shown` / `Feasibility: Option 2 mechanism renders the mock's layout as shown`. Option 2's illustrative chip values correctly framed as layout reference, not live data.
8. Options are genuinely distinct -- Option 2 adds a `distinctValuesFor()`-driven quick-chip row Option 1 lacks. No disguised status quo.
9. Anti-Practices / Definition of Done: no Dummy alternative, no Sprint-or-rush, both options apply uniformly across all three tabs.
10. `Invariants: supersedes ADR-12, ADR-16 -- fixed-dropdown filter-input mechanism` -- correctly invoked, real proposed alternative in both options.
11. Placement ladder: genuine >=2-option decision, correctly an ADR.

No blocking findings.
