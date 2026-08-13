---
status: Accepted
date: 2026-08-13
deciders: dennislwm
---

# User wants Collection and Value trend to stay reachable as persistent tabs, not a one-off pushed screen that tears down on back-navigation

## Context and Problem Statement

`lib/main.dart:20` sets `MaterialApp(home: CollectionListScreen(...))` --
there is no navigation shell, no route table, no bottom nav. The only path
to `ValueTrendScreen` is a `Navigator.push(MaterialPageRoute(...))` from an
AppBar icon on `CollectionListScreen`
(`lib/screens/collection_list_screen.dart:188-196`), and `ValueTrendScreen`
owns its own separate `Scaffold`+`AppBar`
(`lib/screens/value_trend_screen.dart:116-117`), confirming it's a
one-shot pushed route, not a tab body. Every push tears the destination
down on back-navigation -- filter state, scroll position, and any other
in-memory UI state on the value-trend screen is discarded the moment the
user backs out, only to be rebuilt from scratch on the next push (the
persisted `shared_preferences` filter from ADR-12/REQ-015 survives, but
transient UI state does not). No ADR currently governs app-level
navigation structure: ADR-04 governs list-to-detail navigation *within*
`CollectionListScreen` (`PageView` next/prev between items); ADR-12 governs
`ValueTrendScreen`'s own content. Neither decides how the app's top-level
screens relate to each other.

## Decision Drivers

* `lib/main.dart:20` -- `home: CollectionListScreen(database: database)`,
  no shell/router to extend, confirmed by direct read.
* `lib/screens/collection_list_screen.dart:188-196` -- the "Value trend"
  navigation is a one-shot `Navigator.push`, not a tab.
* `lib/screens/value_trend_screen.dart:116-117` -- a separate `Scaffold`,
  confirming a pushed route.
* `lib/screens/collection_list_screen.dart:251-258` -- `CollectionListScreen`
  already pushes `ItemDetailScreen` (ADR-04's list-to-detail navigation) via
  `Navigator.of(context).push`. Today there is only one `Navigator` in the
  whole app (the implicit root one `MaterialApp` creates), so this push
  covers the full screen -- confirmed by direct read, correcting an earlier
  draft's mistaken claim that no screen pushes a child route today.
* `Decisions.md` -- no ADR title mentions navigation/tab structure; checked
  directly, no overlap.
* `Requirements.md` / `Deferred.md` -- no REQ or deferred entry mentions a
  navigation shell/bottom nav/tabs.
* https://api.flutter.dev/flutter/widgets/IndexedStack-class.html --
  verified via fetch: "A Stack that shows a single child from a list of
  children," each child "keeping their respective states."
* https://pub.dev/documentation/go_router/latest/go_router/StatefulShellRoute-class.html
  -- verified via fetch: "creates separate Navigators for each of its
  nested branches, making it possible to build an app with stateful nested
  navigation... convenient when for instance implementing a UI with a
  BottomNavigationBar, with a persistent navigation state for each tab,"
  via `StatefulNavigationShell.goBranch`.
* https://pub.dev/packages/persistent_bottom_nav_bar -- checked and set
  aside: provides per-tab `Navigator` stacks behind a bottom nav bar, but
  last published roughly 2 years before this proposal per its own pub.dev
  page -- materially staler than the other two options below.
* `pubspec.yaml` -- confirmed no navigation package (`go_router`,
  `persistent_bottom_nav_bar`, etc.) is a dependency today.
* `reference/shiny/collection-list.png` + `.md` -- human-saved screenshot
  of the Shiny app (source of the `ShinyExport` format holovault already
  imports) shows a 5-icon persistent bottom nav bar fixed at the screen
  bottom while the collection list scrolls above it -- real prior art for
  a persistent tab shell in this exact problem domain. Shiny's own website
  and App Store listing were also checked; neither describes the
  navigation mechanism in text, so the screenshot is the load-bearing
  evidence here.

## Considered Options

* Option 1: native `IndexedStack` + `BottomNavigationBar` -- zero new
  dependency, both are Flutter platform widgets. Keeps every tab's widget
  subtree and in-memory state alive while swapping which one is visible
  (verified: `IndexedStack` explicitly documents state-preservation). The
  existing `ItemDetailScreen` push (`collection_list_screen.dart:251-258`)
  is unaffected -- it already uses the single root `Navigator` today and
  keeps doing so under this option, so it still covers the full screen
  (including the tab bar) exactly as it does now. What Option 1 gives up is
  a *per-tab-scoped* back-stack: if a pushed screen inside one tab should
  ever stay open while the user switches to the other tab and back
  (invisible-but-preserved, tab bar remaining on top), `IndexedStack` alone
  cannot do that -- no current screen asks for this behavior, only the
  possibility is foreclosed.
* Option 2: `go_router`'s `StatefulShellRoute` -- pub.dev package (Flutter
  team's officially recommended router), gives each tab its own
  independent `Navigator`/back-stack, so a pushed detail screen inside one
  tab would stay open, tab bar visible, while the user switches to the
  other tab and back -- a real behavior change from today's full-screen
  push, not just a risk-avoidance measure. Larger surface: adopting
  `go_router` also replaces the app's implicit `Navigator` usage elsewhere
  (`CollectionListScreen`'s existing push to `ItemDetailScreen` per ADR-04,
  and the current push to `ValueTrendScreen` this ADR is replacing) with
  declarative routes, a wider change than the tab bar alone requires.
* Option 3: Status quo -- keep the AppBar-icon push/pop. Rejected as the
  option being challenged, kept for completeness.

## Decision Outcome

Option 1 (`IndexedStack` + `BottomNavigationBar`) -- Accepted at GATE B by
the operator, 2026-08-13. Option 2 remains available as a future ADR if a
concrete need for per-tab navigation stacks (a pushed screen surviving a
tab switch) is evidenced later.

### Consequences

* Good (Option 1), because it closes the actual named gap -- tab state
  torn down on back-navigation -- with zero new dependency and the
  smallest diff, matching this wiki's ponytail-first Design consultations
  rule (native platform feature outranks a package).
* Good (Option 1), because it does not regress the existing
  `ItemDetailScreen` push -- that push already covers the full screen via
  the app's single root `Navigator` today, and continues to behave
  identically under Option 1, since `IndexedStack` doesn't introduce a
  nested `Navigator` of its own.
* Good (Option 1), because no current screen asks for a push that stays
  open, tab bar visible, across a tab switch -- ponytail rung 1 (does this
  need to exist at all) applies to that specific behavior Option 2 would
  add.
* Bad (Option 1), because it forecloses that behavior (a pushed screen
  surviving a tab switch with the tab bar still visible) without a larger
  router migration later, if a future screen inside a tab ever needs it.
* Neutral, because Option 2 remains available as a future ADR if that
  specific behavior is evidenced as needed later -- this ADR does not
  foreclose it, only declines to adopt a wider router migration
  speculatively now.

## References

`lib/main.dart`; `lib/screens/collection_list_screen.dart`;
`lib/screens/value_trend_screen.dart`;
[IndexedStack on api.flutter.dev](https://api.flutter.dev/flutter/widgets/IndexedStack-class.html);
[StatefulShellRoute on pub.dev](https://pub.dev/documentation/go_router/latest/go_router/StatefulShellRoute-class.html);
`reference/shiny/collection-list.png` (Shiny app persistent bottom nav
precedent, see [[reference/shiny/collection-list.md]]).

Option 1 mockup: [`mockups/adr-15-option-1-indexedstack-bottomnav.html`](../mockups/adr-15-option-1-indexedstack-bottomnav.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-15-option-1-indexedstack-bottomnav.html)).

Option 2 mockup: [`mockups/adr-15-option-2-gorouter-statefulshell.html`](../mockups/adr-15-option-2-gorouter-statefulshell.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-15-option-2-gorouter-statefulshell.html)).
