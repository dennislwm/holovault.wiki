---
status: Accepted
date: 2026-08-14
deciders: dennislwm
---

**Notes:** discovered via loop-inbox RESEARCH brief (category gap, no
pyholofoil precedent). GATE A: Pass (1 non-blocking citation fix --
`main.dart:20-24` corrected to `20-23`). GATE B: Accept -- Option 2
(`flex_color_scheme`, scheme: `FlexScheme.ebonyClay`), 2026-08-14.
REQ-040 implemented, GATE C: Pass, see loop-work@0aa7b81.

# User wants a consistent visual theme (color scheme, typography) shared across all three tabs, not each screen independently falling back to Flutter's unconfigured Material defaults and inventing its own primary-content widget

## Context and Problem Statement

`lib/main.dart:20-23` declares `MaterialApp(title: 'holovault', home:
HolovaultShell(...))` with no `theme:` property, so every screen falls
back to Flutter's own unconfigured Material defaults -- no shared color
scheme, no shared typography. This shows up concretely: the three tabs
diverge in widget choice for equivalent "scrollable rows of data" content
-- `BestReturnsScreen` renders a `DataTable` (`best_returns_screen.dart:
184`) while `ValueTrendScreen` and `CollectionListScreen` both use
`ListView`/`ListView.builder` (`value_trend_screen.dart:85`,
`collection_list_screen.dart:338`) -- and the codebase has exactly one
inline `TextStyle` override anywhere (`collection_list_screen.dart:176`,
a bare `fontWeight: FontWeight.w600`), with no shared TextStyle/theme
constant to route it through. Any future visual change (spacing, colors,
font) has to be hand-duplicated per screen with no single point of
control.

## Decision Drivers

* `lib/main.dart:20-23` -- `MaterialApp` has no `theme:` argument;
  confirmed by direct read.
* `pubspec.yaml` -- grepped for `theme|google_fonts|flex_color_scheme`,
  zero matches; no theme/font package installed today.
* `lib/screens/best_returns_screen.dart:184` -- `DataTable` for that
  tab's primary content.
* `lib/screens/value_trend_screen.dart:85` -- `ListView` for equivalent
  content.
* `lib/screens/collection_list_screen.dart:338` -- `ListView.builder` for
  equivalent content.
* `lib/screens/collection_list_screen.dart:176` -- the codebase's only
  inline `TextStyle` override, grepped across all three screen files; no
  shared TextStyle/theme constant exists anywhere.
* `../13pyholofoil.wiki/Decisions.md` and `decisions/*.md` -- grepped for
  "theme"/"design system"/"styling"/"css", zero hits; a fresh category
  gap, not a reframe of an existing sibling decision.
* `https://docs.flutter.dev/cookbook/design/themes` -- confirms native
  `ThemeData` on `MaterialApp` (`colorScheme`, `textTheme`) provides an
  app-wide shared color/typography source, read anywhere via
  `Theme.of(context)`.
* `https://pub.dev/packages/flex_color_scheme` -- confirms the package's
  stated purpose is closing gaps native `ThemeData` factories leave
  (legacy Material component colors not fully following a defined
  `ColorScheme`), plus 66 prebuilt schemes and Material-3 seed-color
  generation as added conveniences native `ThemeData` doesn't provide
  directly.

**Non-blocking note (out of scope for this ADR):** discovery also
surfaced that `ADR-16` (Accepted, `BestReturnsScreen`'s `DataTable`) never
cites or reconciles `ADR-04`'s explicit "no desktop-style data table on
mobile" constraint (`decisions/adr-04-mobile-browse-edit-ui.md:13`,
scoped to browsing the full collection's many fields). `ADR-16`'s table
is a small, few-column ranked list, a materially different shape from
what ADR-04 rejected -- likely a legitimate scope distinction, but never
stated as one. Flagged for a human's attention, not acted on here; this
ADR's own Considered Options don't touch which widget `BestReturnsScreen`
uses.

## Considered Options

* Option 1: native `ThemeData` -- add a `theme: ThemeData(colorScheme:
  ColorScheme.fromSeed(seedColor: ...), textTheme: ...)` argument to
  `MaterialApp` in `lib/main.dart`, and replace the one existing inline
  `TextStyle` override (`collection_list_screen.dart:176`) with a
  reference to the shared `TextTheme` (e.g. `Theme.of(context).textTheme.
  titleMedium`). Zero new dependency -- `ThemeData`/`ColorScheme`/
  `TextTheme` are all part of the Flutter SDK already imported everywhere
  via `package:flutter/material.dart`. Does not touch the `DataTable`
  vs. `ListView` widget-choice divergence -- that is a separate, larger
  decision (unifying primary-content rendering across tabs) this ADR
  does not scope in.
* Option 2: `flex_color_scheme` package -- same `ThemeData` wiring as
  Option 1, but generated via `FlexThemeData.light(scheme: ...)` /
  `.dark(...)` instead of hand-built `ColorScheme.fromSeed`. Buys 66
  prebuilt color schemes and closes native `ThemeData`'s known gap where
  some legacy Material component properties (e.g. certain `ButtonStyle`
  defaults) don't fully follow the defined `ColorScheme` without manual
  overrides -- `flex_color_scheme` patches those automatically. Adds one
  new dependency (`^8.x`, per pub.dev) for a codebase currently on
  Material widgets that, per a walk of `lib/screens/`, don't obviously hit
  the specific legacy-component gaps this package exists to close (no
  custom `ButtonStyle` overrides found anywhere in the three screens).

## Decision Outcome

Chosen: **Option 2 -- `flex_color_scheme`**, scheme `FlexScheme.ebonyClay`
("Ebony clay deep blue grey and watercourse green theme," confirmed
against the package's `FlexScheme` enum source) -- picked as a visual
match for `mockups/holovault.png`'s navy-blue-dominant logo with
teal/green gradient accents. The operator weighed the low migration cost
either direction (Option 1 <-> Option 2 is a `main.dart`-only change, see
Consequences) against Option 2's lower up-front cost for a curated,
ready-made palette instead of hand-tuning a `ColorScheme.fromSeed()`, and
judged the risk/reward favorable for starting with Option 2 directly.

### Consequences

* Good (Option 1), because it needs no new dependency and directly wires
  Flutter's own intended mechanism for exactly this problem -- a shared
  color/typography source read via `Theme.of(context)`.
* Good (Option 2), because it removes the manual work of picking and
  tuning a `ColorScheme` by hand, and pre-solves legacy-component-color
  gaps if this codebase ever grows into them.
* Bad (Option 1), because achieving `flex_color_scheme`'s legacy-gap
  coverage or its prebuilt-scheme convenience would mean hand-rolling
  equivalents later if the need arises.
* Bad (Option 2), because it adds a real dependency for gaps this
  codebase's current widget usage doesn't appear to hit yet -- unverified
  need at ADR time, not a demonstrated one.
* Neutral, because neither option touches the `DataTable`/`ListView`
  widget-choice divergence across tabs -- that stays exactly as it is
  today regardless of which option is chosen here.

## References

`lib/main.dart`; `lib/screens/best_returns_screen.dart`;
`lib/screens/value_trend_screen.dart`; `lib/screens/collection_list_screen.dart`.

No mocks: both options are a cross-cutting color/typography source, not a
new or changed widget, screen, or layout -- per this wiki's mock rule,
only options that introduce new/changed UI structure need one.

## Gate A Findings

Permission prompts: none.

**Verdict: Pass**

1. All Decision Drivers verified against actual code/docs: `main.dart`'s
   missing `theme:`, zero theme/font packages in `pubspec.yaml`, the
   `DataTable`/`ListView`/`ListView.builder` widget-choice claims, the
   sole `TextStyle` override, zero pyholofoil precedent, `flex_color_scheme`'s
   pub.dev-sourced purpose statement -- all hold as stated.
2. Genuine 2-option decision, no disguised status quo, no Dummy alternative.
3. `Invariants: none broken` -- no listed `Implementation.md` invariant
   concerns theming/color/typography.
4. `Mockup: N/A` -- both options are cross-cutting style sources consumed
   via `Theme.of(context)`, not a new widget/screen/layout; the mock rule
   correctly does not apply.
5. Non-blocking note (ADR-16/ADR-04) verified: ADR-16 cites no ADR-04
   reference; ADR-04's rejection is genuinely scoped to a many-field
   collection browse, a different shape from ADR-16's few-column ranked
   list.
6. One trivial citation-drift fix: `main.dart:20-24` corrected to `20-23`
   (`MaterialApp(` opens at 20, closes at 23) -- did not affect the
   substance of the claim it supported.

No blocking findings.
