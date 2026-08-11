---
status: Rejected
date: 2026-08-10
deciders: dennislwm
---

# User wants to scan a printed label/QR code on a physical card and have holovault jump straight to that card's collection entry, instead of manually searching or scrolling a list to find it

## Context and Problem Statement

`../20playradar.wiki`'s `PhysicalCollectionQRLabelPipeline.md` names the
underlying problem directly: past 50-100 physical cards, visual
identification becomes a bottleneck, and pulling a card from storage to
read it defeats the point of organized storage. holovault already has a
unique, stable key per item (`importedId`, `TextColumn.unique()`,
`database.dart:12`) -- scanning a label only needs to decode a string and
look that string up, no new schema. This ADR decides HOW to scan: which
Flutter package decodes a QR/barcode, assuming the decoded string is
looked up directly against `importedId` (the label-generation side --
producing and printing the label -- is out of scope here, a separate
future ADR if evidenced).

Flutter's own `camera` package has no built-in barcode/QR detection --
verified directly against [its pub.dev page](https://pub.dev/packages/camera),
whose stated feature list ("Display live camera preview... Snapshots...
Record video. Add access to the image stream from Dart") names no
barcode/QR capability. A third-party package is required either way; the
decision is which one.

**Local evidence, checked directly rather than assumed:** the 50-100 item
threshold above is playradar's own operator's lived experience, not
holovault's by default -- but holovault's real on-device database (iOS
Simulator container,
`.../Containers/Data/Application/.../holovault.sqlite`, populated from
the real `ShinyExport-20260808.json` import used to verify REQ-012/013)
confirms `SELECT COUNT(*) FROM collection_items` = 323 -- well past the
cited threshold. (An earlier check of this ADR's own draft mistakenly
queried the wrong container -- the macOS-native path, which is genuinely
empty -- and reported 0; corrected here against the actual iOS Simulator
data the app has been tested against.) This is the same rung-1 standard
ADR-12 already applied to its own Option 2
(rejected for lacking lived-use evidence) -- GATE B should weigh this
knowingly, not assume the threshold has been crossed.

## Decision Drivers

* EVIDENCE (`../20playradar.wiki/radar/techniques/PhysicalCollectionQRLabelPipeline.md:10-13`):
  "When a physical card collection grows past 50-100 items, visual
  identification becomes a bottleneck -- pulling a card from a top loader
  to read it defeats the purpose of organised storage. This technique
  bridges a digital catalog with physical labels, making each card
  self-identifying without internet access."
* EVIDENCE (`../20playradar.wiki/radar/techniques/PhysicalCollectionQRLabelPipeline.md:217-220`):
  "Composite key from existing columns. No new identifier column is
  needed. Set code, card number, and condition form a composite key...
  that is human-readable, short, and derivable from data already in the
  catalog" -- confirms the underlying problem is identity-lookup, not new
  schema; holovault's own `importedId` already fills this role.
* EVIDENCE ([mobile_scanner on pub.dev](https://pub.dev/packages/mobile_scanner)):
  verified live -- v7.4.0, published 21 days before this ADR, verified
  publisher, 1.2M downloads, uses AVFoundation/Apple Vision on iOS.
  Bundles camera preview and on-device decode into one widget.
* EVIDENCE ([google_mlkit_barcode_scanning on pub.dev](https://pub.dev/packages/google_mlkit_barcode_scanning)):
  verified live -- v0.15.0, published 33 days before this ADR, verified
  publisher (flutter-ml.dev), supports iOS 15.5+. Decode-only, takes an
  `InputImage` from any camera source -- decoupled from any particular
  camera-preview UI.
* LOCAL (`/Users/dennislwm/fx-git-pull/16holovault/pubspec.yaml:9-18`): no
  camera/scanner dependency exists yet.
* LOCAL (`/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:12`):
  `importedId` is already a unique `TextColumn` -- a ready-made
  scan-to-lookup key, no schema change needed for either option.

## Considered Options

* Option 1: `mobile_scanner` -- one widget bundles camera preview and
  on-device decode, with the library's own built-in scan controls
  (torch, zoom). Fastest to wire up.
* Option 2: `google_mlkit_barcode_scanning` + Flutter's own `camera`
  package -- decode-only, camera-source-agnostic, gives frame-level
  control for a fully custom scan overlay (e.g. a card-shaped viewfinder
  matching holovault's own visual language) instead of the bundled
  library's default chrome.
* Option 3: status quo -- no scan, keep manual search/scroll. Rejected as
  the option being challenged, kept for completeness.

## Decision Outcome

**Rejected at GATE B.** This ADR's mechanism assumed a scannable code
(QR/barcode) already exists on the physical card or its label -- but no
real TCG export field carries one, and no label-printing step exists in
holovault to create one. Every Considered Option here decodes a code that
does not exist; there is nothing to scan. Confirmed by the human decider:
"there is no scannable code field, unless you can scan an image of the
card" -- image-based visual card recognition is a materially different
problem (matching a photo against card art/text, not decoding an encoded
string) with no evidenced approach, dependency, or local data to build
against. Kept as Rejected rather than Deferred: there is no "Add when"
trigger to state, since the missing ingredient (a code on the card itself)
is outside holovault's control to create.

### Consequences

* Good (Option 1), because it closes a real, evidenced gap (physical
  card identification bottleneck past 50-100 items) with the least new
  code -- one widget, no manual camera-frame plumbing.
* Bad (Option 1), because the scan screen's chrome (torch/zoom controls)
  is the library's own default, not something holovault's own design
  language controls.
* Good (Option 2), because it gives full control over the scan overlay's
  visual design and leaves room for future logic that inspects individual
  camera frames (e.g. confidence scoring, crop region) without switching
  packages later.
* Bad (Option 2), because it is strictly more code for the same
  end-user outcome today -- pairing a separate camera package with a
  decode-only plugin, versus one bundled widget -- with no evidenced need
  yet for the custom-overlay/frame-level-control payoff it buys.
* Neutral, because both options share the same lookup mechanism
  (`importedId`) and schema (none needed) -- switching between them later
  is a UI-layer change, not a data-migration.

## References

`../20playradar.wiki/radar/techniques/PhysicalCollectionQRLabelPipeline.md`;
`lib/database/database.dart`; `pubspec.yaml`;
[mobile_scanner on pub.dev](https://pub.dev/packages/mobile_scanner);
[google_mlkit_barcode_scanning on pub.dev](https://pub.dev/packages/google_mlkit_barcode_scanning);
[camera on pub.dev](https://pub.dev/packages/camera).

Option 1 mockup: [`mockups/adr-13-option-1-mobile-scanner.html`](../mockups/adr-13-option-1-mobile-scanner.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-13-option-1-mobile-scanner.html)).

Option 2 mockup: [`mockups/adr-13-option-2-mlkit-custom-overlay.html`](../mockups/adr-13-option-2-mlkit-custom-overlay.html)
([rendered preview](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dennislwm/holovault/mockups/adr-13-option-2-mlkit-custom-overlay.html)).
