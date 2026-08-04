---
status: Accepted
date: 2026-08-04
deciders: dennislwm
---

# User wants the rows in a picked CSV/JSON file to actually reach their collection, not stop at a resolved file path

## Context and Problem Statement

ADR-06 (Accepted) resolved file *acquisition* only -- how a path/handle
reaches the app via `file_picker`. It explicitly scoped out parsing that
file into rows and calling `upsertItem()` per row as "separate, not yet
decided work" (`decisions/adr-06-import-file-acquisition.md:56-58`, and
repeated verbatim as a code comment in
`/Users/dennislwm/fx-git-pull/16holovault/lib/screens/collection_list_screen.dart:8-9`).

Today, `_handleImport()` (`collection_list_screen.dart:30-36`) does exactly
what that scope note says and nothing more: it shows a `SnackBar` with the
picked path string. It never reads the file, never parses it, and never
calls `database.upsertItem()`. `upsertItem()` itself
(`database.dart:32-49`) exists and is ready to receive rows, but per
ADR-06's own Consequences is "called today only from tests" -- no
production caller exists. No CSV/JSON parsing dependency is declared in
`pubspec.yaml` either.

## Decision Drivers

* `decisions/adr-06-import-file-acquisition.md:56-58` -- "this ADR decides
  file acquisition only... parsing that file into rows and calling
  `upsertItem()` per row is separate, not yet decided work."
* `/Users/dennislwm/fx-git-pull/16holovault/lib/screens/collection_list_screen.dart:8-9,30-36`
  -- code comment repeats the same scope note; `_handleImport()`'s body
  confirmed by direct read to do nothing beyond a `SnackBar`.
* `/Users/dennislwm/fx-git-pull/16holovault/pubspec.yaml:9-16` -- no CSV/JSON
  parsing dependency exists.
* `Deferred.md`'s "Import record validation" entry is gated on "holovault's
  own CSV/JSON import/parsing code is proposed or implemented" -- confirms
  that code does not exist yet and this ADR is the prerequisite, not a
  duplicate of that deferred entry.
* `/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:32-49`
  -- `upsertItem()` exists, ready to receive rows, no production caller.
* [pub.dev/packages/csv](https://pub.dev/packages/csv) -- v8.0.0, handles
  CSV quoting/escaping, mixed delimiters, line-ending variance, and UTF-8
  BOM/Excel-locale quirks a naive `.split(',')` would silently mis-parse.
* [docs.flutter.dev's "Parse JSON in the background" cookbook](https://docs.flutter.dev/cookbook/networking/background-parsing)
  -- native `compute()`/background-isolate feature: "parsing a very large
  JSON document... if this work takes more than 16 milliseconds, your
  users experience jank," moving parse+write work off the main isolate.

## Considered Options

* Option 1: Hand-rolled parsing, main isolate -- `jsonDecode` for JSON,
  manual `.split(',')`/`.split('\n')` for CSV, called directly in
  `_handleImport()`. Zero new dependency. Breaks on quoted commas,
  embedded newlines, or a UTF-8 BOM in a real CSV export; a large file
  blocks the UI thread during parse.
* Option 2: `csv` package (pub.dev), main isolate -- correct CSV parsing
  (quoting, delimiters, BOM), `jsonDecode` for JSON, still called directly
  on the UI isolate. Fixes the correctness gap Option 1 has; a large file
  can still jank the UI during parse+write.
* Option 3: `csv` package plus `compute()`/background isolate for the
  parse+row-write work -- closes both the correctness gap (Option 2) and
  the UI-jank gap (native Flutter mechanism, no new dependency for this
  part). Adds an isolate boundary: only isolate-safe (non-`Database`)
  values can cross it, so the write side (`upsertItem`, which touches
  drift's connection) cannot run inside `compute()` itself -- parsing runs
  in the isolate, the resulting rows cross back, and the writes run on the
  main isolate afterward. More moving parts than Option 2, not a drop-in.

## Decision Outcome

Chosen option: **Option 2** (`csv` package, main isolate), 2026-08-04.
Option 1 is rejected outright -- it reproduces a correctness bug
(mis-parsed CSV) that a zero-cost, already-verified pub.dev package avoids
entirely, so there is no real saving to weigh it against. Option 3 solves
a real problem (UI jank on a large import) that has not yet been
demonstrated against holovault's actual expected file sizes; adding the
isolate boundary now would be designing for an unmeasured performance
constraint rather than a demonstrated one. Implemented via REQ-004.

### Consequences

* Good (Option 2), because it closes the actual reproduced gap (rows never
  reach the database) with a single, already-verified dependency.
* Good (Option 2), because it does not block Option 3 later -- if a real
  jank complaint or a large real-world export size is measured, the parse
  step can move into `compute()` without changing the `csv` package choice
  itself.
* Bad (Option 2), because a sufficiently large import file will jank the
  UI during parse+write, with no measurement yet of what "sufficiently
  large" means for holovault's real users.
* Neutral, because this ADR does not decide re-import/delete-on-missing
  semantics (Deferred, `Deferred.md`'s ADR-02 entry) or override-field
  merge (Held, ADR-03) -- both stay exactly as already gated.

## References

`decisions/adr-06-import-file-acquisition.md` (Accepted, 2026-08-03);
[pub.dev/packages/csv](https://pub.dev/packages/csv);
[Flutter cookbook: parse JSON in the background](https://docs.flutter.dev/cookbook/networking/background-parsing).
