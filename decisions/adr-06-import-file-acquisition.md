---
status: Accepted
date: 2026-08-03
deciders: dennislwm
---

# User wants to bring a CSV/JSON collection export file, sitting elsewhere on their iOS device, into holovault for import

## Context and Problem Statement

Nothing in holovault reads a source file today. A filesystem check of
`lib/` (`main.dart`, `database/{database.dart,database.g.dart}`,
`screens/{collection_list_screen.dart,item_detail_screen.dart}`) confirms
no file-read/import code exists anywhere, and `pubspec.yaml` has no
file-picking or share-receiving dependency. `upsertItem()` is the only
path into `CollectionItems`, called today only from tests.

`13pyholofoil` has no analog for this specific problem: it is a CLI
process that takes an explicit `json_path` argument or scans a fixed
`input/` folder (`13pyholofoil.wiki/decisions/adr-02-input-drop-folder-contract.md`).
That ADR's own fork (single-file vs. scan-all) collapsed once "each export
supersedes the previous" was assumed, and pyholofoil's own
`Requirements.md` (REQ-008/REQ-009) treats file *parsing* as REQ-shaped,
not ADR-shaped -- a folder-scanning CLI process has only one obvious way
to acquire a file. iOS has no such folder: a sandboxed app cannot read an
arbitrary "input/" directory the way a Mac CLI can. This ADR is scoped one
level up from pyholofoil's -- not "which file in a folder," but "how does
a file get into the app's sandbox at all" -- because that axis has no
CLI-side analog and does not collapse the same way.

## Decision Drivers

* `13pyholofoil.wiki/decisions/adr-02-input-drop-folder-contract.md` -- confirms pyholofoil never decided a real "how does the process receive the file" architecture beyond the collapsed single-file-vs-scan-all fork; nothing to mirror directly.
* iOS app sandboxing has no writable arbitrary directory a user can drop a file into ahead of time -- the app must either ask the OS for a file (a picker) or be handed one (a share/receive intent). Both are genuine, different platform mechanisms, not variations of one.
* [file_picker](https://pub.dev/packages/file_picker) -- verified live via WebFetch: v11.0.3, published 3 days before this tick, supports iOS (including iCloud Drive) via a native file-explorer dialog.
* [receive_sharing_intent](https://pub.dev/packages/receive_sharing_intent) -- verified live via WebFetch: v1.9.0, published 39 days before this tick, verified publisher, lets a Flutter iOS app receive a file from another app's share sheet via an iOS Share Extension target.
* `/Users/dennislwm/fx-git-pull/16holovault/lib/` (ls) -- confirmed no file-picking or share-receiving dependency exists yet; greenfield decision.

## Considered Options

* Option A: `file_picker` -- user opens holovault, taps an "Import" action, gets the native iOS document picker (Files app, iCloud Drive, other cloud providers), selects a file.
* Option B: `receive_sharing_intent` + an iOS Share Extension target -- user is in another app (Files, Mail, a browser) viewing/holding the export file, taps Share, picks holovault from the share sheet.
* Option C: both -- ship the picker first (Option A), add the Share Extension later as a REQ once the picker path is real and the added value of a second entry point is concrete.

## Decision Outcome

Chosen option: **Option A** (`file_picker`). Accepted at GATE B on
2026-08-03, per ponytail rung 5 (single new dependency, no native Xcode
target to hand-configure) over Option B's real but heavier cost (a second
Xcode build target, `Info.plist` extension-point wiring,
`NSExtensionActivationSupportsFileWithMaxCount` configuration) for a
capability -- a second entry point into import -- not yet demonstrated as
needed. Option C names the natural upgrade path without committing to it
now; Option B remains available as a future REQ.

Scope note: this ADR decides file *acquisition* only (how a path/handle
reaches the app) -- parsing that file into rows and calling `upsertItem()`
per row is separate, not yet decided work.

### Consequences

* Good (Option A), because it is the minimum mechanism that makes import
  possible at all -- one dependency, one UI action, no native build-target
  work.
* Good (Option A), because it directly covers iCloud Drive, the most
  likely real-world location for a TCG collection export on iOS.
* Bad (Option A), because it requires the user to already be inside
  holovault and know to tap "Import" -- no "hand it a file from
  elsewhere" flow.
* Bad (Option B), because it requires an iOS Share Extension target
  (native Xcode configuration, not pure Dart/Flutter), a real ongoing
  maintenance surface Option A does not have.
* Neutral (Option C), because it is not a fourth mechanism, just Option A
  now with Option B named as the deliberate next REQ if the picker-only
  flow proves insufficient.

## References

`13pyholofoil.wiki/decisions/adr-02-input-drop-folder-contract.md`;
`13pyholofoil.wiki/Requirements.md` (REQ-008/REQ-009);
[file_picker](https://pub.dev/packages/file_picker);
[receive_sharing_intent](https://pub.dev/packages/receive_sharing_intent).
