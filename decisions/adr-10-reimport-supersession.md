---
status: Accepted
date: 2026-08-06
deciders: dennislwm
---

# User wants a re-import of an updated collection export to remove or flag items that no longer appear in the new file, instead of leaving every previously-imported row accumulating forever

## Context and Problem Statement

`_handleImport()` (`collection_list_screen.dart:113-127`) only upserts:
each row is inserted or updated by `importedId`, but nothing removes a
`CollectionItems` row whose `importedId` is absent from a newer import.
A user who sells or removes a card, then re-imports a fresh export, still
sees the old row forever.

This was previously parked in `Deferred.md` as "ADR-02: re-import
supersession semantics," specifically because pyholofoil -- the closest
precedent for this exact problem domain -- had never solved it either.
That is no longer true.

## Decision Drivers

* `13pyholofoil.wiki` REQ-035 (Done, `13pyholofoil@c206469`): "every
  ShinyExport is a full-inventory snapshot, not a partial extract
  (operator-confirmed)," so `load_products()` must hard-delete any row
  whose `id` is absent from the current run's file.
* `13pyholofoil/app/transform.py:299-306` -- the real implemented
  mechanism: `DELETE FROM products WHERE id NOT IN (<ids in this run>)`,
  run every `load_products()` call, right after the upsert.
* `Deferred.md:6-35` -- holovault's own ADR-02 entry, whose "Add when"
  trigger ("pyholofoil resolves this itself with an Accepted ADR") has
  fired in substance (a real, non-hypothetical mechanism now exists to
  mirror), though not in its literal wording (REQ-035 is a REQ, not an
  ADR -- pyholofoil's own GATE A deliberately kept it REQ-shaped).
* `decisions/adr-03-override-schema-extension.md:1-18` -- ADR-03 (the
  overrides/merged-view layer) is still `Proposed`, `Held`, not
  implemented. Confirmed via `database.dart:10-35`: no overrides table
  exists yet. So pyholofoil's other half of this mechanism -- preserving
  override data across a deleted row via `FULL OUTER JOIN`/`COALESCE` --
  has no holovault-side equivalent to attach to yet. Nothing here decides
  that; it stays exactly as Held.
* [drift writes docs](https://drift.simonbinder.eu/dart_api/writes/) --
  verified via WebFetch: `delete(table)..where(...)` supports a
  membership/`isNotIn` expression, the direct Dart equivalent of
  pyholofoil's `DELETE ... WHERE id NOT IN (...)`.
* [drift transactions docs](https://drift.simonbinder.eu/docs/transactions/)
  -- verified via WebFetch: `transaction()` runs a function atomically,
  with no partial-write visible until it completes.

## Considered Options

* Option 1: Targeted diff-delete -- after the existing upsert loop,
  delete any `CollectionItems` row whose `importedId` is not in the
  just-imported set: `delete(collectionItems)..where((t) =>
  t.importedId.isNotIn(ids))`. Directly mirrors pyholofoil's real
  mechanism.
* Option 2: Full-replace inside a transaction -- wrap the whole import in
  `database.transaction()`, deleting every existing row and reinserting
  all rows from the new file. Atomic by construction, and would also
  close REQ-007's separate atomicity gap as a side effect -- but
  conflates two independent concerns (re-import supersession and import
  atomicity) into one diff.
* Option 3: Soft-delete flag column -- add a boolean column (e.g.
  `removed`), set `true` for any row absent from the current import
  instead of hard-deleting. Preserves history, but every existing and
  future query against `CollectionItems` needs a `WHERE NOT removed`
  filter forever, and this is the third option `Deferred.md`'s own text
  already named without deciding.

## Decision Outcome

**Option 1: Targeted diff-delete.** GATE B accepted, 2026-08-06. It mirrors
pyholofoil's working precedent directly, and keeps this ADR scoped to one
concern -- re-import supersession -- rather than bundling in REQ-007's
atomicity fix (Option 2) or an unbounded soft-delete filter obligation
(Option 3). Option 2's stated secondary benefit -- also closing REQ-007's
atomicity gap -- is moot: REQ-007 already wraps `_handleImport()` in
`database.transaction()` (`collection_list_screen.dart:119-127`, GATE C:
Pass), closing that gap independently before this decision.

### Consequences

* Good (Option 1), because it directly mirrors pyholofoil's own Accepted
  precedent (REQ-035) for the identical problem, with a real Dart
  equivalent already available in `drift` (rung 5, already-installed
  dependency -- no new package).
* Good (Option 1), because it's a small, additive diff: one `delete()`
  call after the existing upsert loop, no change to `upsertItem()` or
  the table schema.
* Bad (Option 1), because it does not address REQ-007's separate
  atomicity gap -- an interrupted import could still hard-delete rows
  from a partial reinsert. REQ-007 stays its own fix.
* Neutral, because pyholofoil's `FULL OUTER JOIN`/`COALESCE` preserved-
  override half of this mechanism has no holovault equivalent yet --
  ADR-03 is still Held, with no overrides table to preserve data into.
  This ADR does not decide ADR-03's timeline.

## References

`13pyholofoil.wiki/Requirements.md` REQ-035;
`13pyholofoil/app/transform.py:299-306`;
`Deferred.md` (ADR-02 entry, being removed by this ADR's acceptance);
`decisions/adr-03-override-schema-extension.md` (Held, unaffected);
[drift writes](https://drift.simonbinder.eu/dart_api/writes/);
[drift transactions](https://drift.simonbinder.eu/docs/transactions/).
