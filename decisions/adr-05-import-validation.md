---
status: Rejected
date: 2026-08-03
deciders: dennislwm
---

# User wants a malformed CSV/JSON import record to fail loudly, not silently produce a corrupt or partial collection item

## Context and Problem Statement

holovault's persistence layer (`AppDatabase`, ADR-01) already has an
idempotent, non-nullable `upsertItem()`
(`/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:32-49`
-- `importedId` and `name` are required `String` parameters). But no
CSV/JSON parsing or import code exists anywhere in the app yet -- a
filesystem check of `lib/` turns up only `main.dart`, `database.dart`/
`.g.dart`, `item_detail_screen.dart`, and `collection_list_screen.dart`; no
file reads a source CSV/JSON at all. `pubspec.yaml:9-16` confirms no
CSV/JSON parsing or validation package is a dependency either.

`13pyholofoil`, the closest precedent for this same import domain, hit
this exact problem for its own transform step: `load_products()` derives
its expected record shape from `records[0]` only, then writes every other
record via `r.get(c)` -- a later record missing a key `records[0]` had (a
renamed, dropped, or export-format-drifted field) silently resolves to
`None`, corrupting a downstream keyed write with no error and no signal
(`13pyholofoil.wiki/decisions/adr-15-transform-input-validation.md`,
Accepted 2026-07-25).

**Ponytail rung 1 check:** holovault has no import mechanism yet for this
decision to attach to -- no `load_products()`-equivalent, no
parsed-record loop, no downstream keyed write a malformed record could
corrupt today. Pyholofoil's failure mode is not yet reproducible here
because the code path that would produce it doesn't exist. Proposed
anyway, since GATE A owns the YAGNI call, not the proposer -- but the
honest answer to "does this need to exist right now" is: not obviously yes.

## Decision Drivers

* `/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:32-49` -- `upsertItem()` already requires non-nullable `importedId`/`name`; nothing upstream of it yet parses or validates a source file, so a caller passing a missing/drifted field has no current path to even reach this function programmatically -- the gap is hypothetical against today's codebase, not demonstrated against it (unlike pyholofoil's ADR-15, which replayed a real record through real code).
* `13pyholofoil.wiki/decisions/adr-15-transform-input-validation.md` -- precedent: field-presence validation, not type/format, chosen there via `jsonschema` (Option 2) over a stdlib-only presence check (Option 3) per an explicit GATE B override.
* No REQ in this wiki names CSV/JSON import as a capability at all (`Requirements.md` does not exist yet in this wiki) -- there is no tracked requirement this ADR's mechanism would even implement against.

## Considered Options

* Option A: Defer this decision entirely -- add a `Deferred.md` entry with an "Add when" trigger of "holovault's import/parsing code first exists," since there is nothing yet to validate.
* Option B: `jsonschema`-equivalent for Dart (e.g. `json_schema` on pub.dev) -- mirror pyholofoil's chosen mechanism now, ahead of the import code it would validate.
* Option C: stdlib-only presence check (a plain Dart function asserting required keys before any write) -- mirrors pyholofoil's own un-chosen fallback (its Option 3), zero new dependency.

## Decision Outcome

Not decided by this proposal -- left to GATE B. Recommendation, stated
honestly per ponytail rung 1: **Option A (defer)**. Nothing in this
codebase parses a CSV/JSON file yet; proposing a specific validation
mechanism (B or C) now means guessing at the shape of import code that
does not exist, rather than deciding it against a real gap the way
pyholofoil's ADR-15 did. The "Add when" trigger writes itself: when
holovault's own import/parsing code is proposed or implemented (almost
certainly its own ADR first, given ADR-01 through ADR-04 never decided
*how* a CSV/JSON file gets read into `upsertItem()` calls in the first
place), this ADR becomes decidable against real code, the same way ADR-15
was.

### Consequences

* Good (Option A), because it avoids designing validation for a shape of
  code that does not exist yet, and keeps the real precedent
  (`13pyholofoil` ADR-15) available to consult again once holovault's own
  import path is real.
* Bad (Option A), because it leaves the underlying risk pyholofoil already
  proved (a `None` field silently corrupting a keyed write) theoretically
  present in holovault's future import code, undecided until then.
* Neutral, because whichever of Option B/C would eventually be chosen,
  pyholofoil's ADR-15 already did the harder work of showing which of the
  two better matches this project's own convention culture (though
  holovault has not yet established a "config over code" convention of
  its own to match against, unlike pyholofoil's `sensitive_fields.json`
  precedent at GATE B override time).

## References

`13pyholofoil.wiki/decisions/adr-15-transform-input-validation.md` (Accepted, 2026-07-25).

## Gate A Findings

Verdict: **Reject**

Findings (worst-first):

1. **Wiki placement ladder violation (blocking).** The ADR's own text concludes, correctly, that rung 1 ("does this need to exist at all?") fails: holovault has zero CSV/JSON import/parsing code in `lib/` (verified — only `main.dart`, `database.dart`/`.g.dart`, `item_detail_screen.dart`, `collection_list_screen.dart` exist, confirmed against `pubspec.yaml:9-16` showing no parsing dependency). Per `CLAUDE.md`'s artifact-placement ladder, "correct but not ready to build" belongs at rung 5 — a `Deferred.md` entry with an "Add when" trigger — not a full ADR document in `decisions/` registered in `Decisions.md` as `Proposed`. The proposer reaches the right conclusion (Option A / defer) but the wrong artifact: it should never have been drafted as `adr-05-import-validation.md` and registered in the ADR index at all. Registering a non-decision in `Decisions.md` also pollutes the ADR triage surface (`triage`'s command spec expects genuine `Proposed` ADRs there).

2. **Certainty test for Deferred (non-blocking, confirms Option A is the right eventual outcome).** Checked whether "holovault's import/parsing code first exists" is a genuine contingency or the guaranteed normal case. Per this wiki's own `CLAUDE.md` project-context line, CSV/JSON import is the app's core function, so the trigger will fire eventually — but it has not fired yet (no import code exists today, and no ADR has even decided how a file gets read into `upsertItem()` calls). So this is a legitimate not-yet-triggered prerequisite, not a "may never occur" mislabel, and not a "guaranteed routine mode already firing" mislabel either. Deferred status (as a `Deferred.md` entry, not an ADR) is correct.

3. **Anti-Practices / Dummy-alternative check: clean.** Option B (`json_schema` on pub.dev) and Option C (stdlib-only Dart presence check) are genuine Dart-native reframes of pyholofoil's Option 2/3, not smuggled Python/SQLite mechanics translated word-for-word. Not a Dummy alternative, not a Sprint/rush (3 options genuinely considered, decision explicitly left open to GATE B).

4. **Decision Drivers pyholofoil citation: satisfies rung 1 evidencing standard.** The citation to `13pyholofoil.wiki/decisions/adr-15-transform-input-validation.md` quotes the underlying problem (`load_products()` deriving shape from `records[0]`, `r.get(c)` silently resolving missing keys to `None`, corrupting a downstream keyed write) rather than just linking it — this is a genuine reframe of the problem in general terms, not a Python-mechanism transplant. This is exactly the kind of citation the rubric weighs favorably. It does not change the outcome above, since the proposer's own rung-1 self-assessment (no reachable code path today) already overrides it.

5. **Invariants: none broken.** `Implementation.md` does not yet exist in this wiki (confirmed — file absent), so per rubric this states unconditionally.

6. **Mockup check: not applicable.** No Considered Option names a widget, screen, or layout mechanism — this ADR is about a validation mechanism, not UI.

Recommendation for the tick (not an instruction, since I don't implement): revert `Decisions.md`'s ADR-05 row and delete `decisions/adr-05-import-validation.md`; the evidenced content is real and should survive as a `Deferred.md` entry — "Add when: holovault's own CSV/JSON import/parsing code is proposed or implemented" — citing the same pyholofoil ADR-15 problem statement already drafted here.
