---
status: Accepted
date: 2026-07-30
deciders: dennislwm
---

# User wants to browse collection items as a list on a mobile screen and edit any item's data or override fields via a detail screen with next/prev navigation, not a desktop-style data table

## Context and Problem Statement

No UI code exists yet (`/Users/dennislwm/fx-git-pull/16holovault/lib/main.dart`
is still the default scaffold placeholder). The operator has already fixed
the overall shape: no table/grid widget (mobile screen width doesn't fit
a multi-column data table for a collection with many fields), browse as a
condensed list, tap an item to open a detail view showing its full
record, with next/prev navigation between items from that detail view.
This ADR decides the concrete implementation mechanism for each of three
pieces that shape requires, not the shape itself.

## Decision Drivers

* The list must be reactive to the underlying data (ADR-01/ADR-03's
  storage layer), not a one-time snapshot.
* The detail/edit screen's field *set* is fixed once the app starts
  (from ADR-03's build-time-bundled config asset), not live-editable by
  the end-user -- a given item may have zero or several such fields, but
  the screen only edits their *values*, never adds or removes field
  definitions. Not fixed at compile time, but fixed by app startup.
* Navigation just needs to exist in some form between items -- buttons,
  swipe, or both -- with no requirement to exclude either mechanism.
  Established directly in this conversation's own requirements
  discussion: buttons must exist, but swipe is not disallowed.
* Every option below verified live via WebFetch this session (package
  versions, maintenance status, official Flutter API docs) rather than
  asserted from memory.

## Considered Options

### A. Reactive list

* A1: `ListView.builder` + `StreamBuilder` wrapping a drift query stream.
* A2: `ListView.builder` + Riverpod `StreamProvider` consuming the same
  underlying stream via `AsyncValue`.

### B. Detail/edit screen with dynamic fields

* B1: [`flutter_form_builder`](https://pub.dev/packages/flutter_form_builder)
  -- actively maintained (v10.3.0+2, published ~5 months before this
  tick, 2.8k likes, 68.3k total downloads -- weekly figure not confirmed),
  built-in support for fields built at runtime.
* B2: Manually built `Column`/`ListView` of `TextFormField`s generated in
  a loop from the merged row's column list, each with its own
  `TextEditingController` -- no new dependency, standard Flutter idiom.
  (A third package, `dynamic_form`, was checked and rejected as weak
  evidence -- unverified publisher, 4 years stale, 18 likes -- not a
  credible real alternative to cite.)

### C. Next/prev navigation

* C1: `PageView` + `PageController` -- supports both swipe and fully
  programmatic `.nextPage()`/`.previousPage()`.
* C2: Index-based state + `Navigator.pushReplacement` rebuilding the
  detail route per index -- simpler, no `PageView` viewport/sizing
  concerns, standard `Navigator` API.

## Decision Outcome

This ADR bundles three sub-decisions because all three implement one
already-fixed UI shape (list -> detail -> next/prev, per the operator's
own stated requirements above), not because they share ADR-01's shape --
ADR-01 had one real decision plus one settled, undisputed implementation
detail; this ADR has three genuinely open sub-decisions, a different
structure, justified on its own terms rather than by analogy.

Chosen, per sub-axis:

* **A: A1** (`ListView.builder` + `StreamBuilder`). No other part of
  holovault adopts Riverpod today (ADR-01/ADR-03 use plain `drift`), so
  A2 would introduce a new state-management pattern for this one screen
  with no other stated need for it.
* **B: B1** (`flutter_form_builder`). A runtime-variable field count (per
  ADR-03) is the documented use case this package's "Dynamic Fields"
  support directly targets, rather than something hand-rolled on top of a
  general-purpose form loop.
* **C: C1** (`PageView` + `PageController`). Since swipe is no longer
  disallowed, `C1` gives strictly more capability than `C2` with nothing
  to suppress or configure away: both swipe navigation and fully
  programmatic `.nextPage()`/`.previousPage()` buttons wired to the same
  `PageController`. This costs a slightly heavier widget than `C2` (see
  Consequences) -- not free, but worth it now that nothing requires
  excluding swipe.

### Consequences

* Good (A1), because it keeps holovault's dependency/state-management
  surface unchanged from ADR-01/ADR-03's plain-`drift` approach, no new
  pattern introduced for one screen alone.
* Good (B1), because a runtime-variable field count (per ADR-03) is
  exactly the documented use case `flutter_form_builder`'s "Dynamic
  Fields" support targets, rather than something hand-rolled on top of a
  general-purpose form loop.
* Bad (B1), because it adds a real dependency (`flutter_form_builder`)
  that a hand-rolled loop (B2) would have avoided -- accepted here
  because the dynamic-field use case is exactly what the package targets,
  not a borrowed-authority justification.
* Good (C1), because it gives both swipe and button-driven navigation
  together, satisfying the buttons requirement while adding swipe as a
  bonus rather than something to suppress.
* Bad (C1), because `PageView`'s viewport/sizing model is a slightly
  heavier widget than a plain `Navigator` route swap (C2) -- accepted
  here since the added capability (swipe, for free) is worth that cost
  now that nothing requires excluding it.
* Bad (A2, rejected), because adopting Riverpod for this one screen, with
  no other stated need for it elsewhere in the app yet, adds a dependency
  and a state-management pattern the rest of the codebase doesn't
  otherwise use.

## References

Verified via WebFetch: [Flutter's long-lists cookbook](https://docs.flutter.dev/cookbook/lists/long-lists)
covers `ListView.builder` for large-list performance, current, nothing
flagged deprecated -- it does not itself cover `StreamBuilder`; pairing
`ListView.builder` with a `StreamBuilder`/stream-driven data source is a
standard, separately-documented Flutter pattern, not something this one
page verifies end-to-end. [`flutter_form_builder`](https://pub.dev/packages/flutter_form_builder)
pub.dev page, [`PageView` API docs](https://api.flutter.dev/flutter/widgets/PageView-class.html).

Depends on [ADR-03](adr-03-override-schema-extension.md) for the merged
data layer this UI reads from and edits against.

Layout mockup: [`mockups/adr-04-list-detail.html`](../mockups/adr-04-list-detail.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-04-list-detail.html))
-- the list and detail screens at real mobile width, annotated with the
mechanism (A1/B1/C1) behind each region. A visual reference reviewed
during GATE B, not verifiable technical evidence like the citations
above.
