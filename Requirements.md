# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-001 | Persist collection items locally via `drift`/`drift native`, surviving app restarts | Done | ADR-01, 2026-07-30 |
| REQ-002 | Browse items as a reactive list (`ListView.builder`+`StreamBuilder`), edit via `flutter_form_builder` detail screen with `PageView` next/prev | Done | ADR-04, 2026-07-30 |
| REQ-003 | Acquire a CSV/JSON file via `file_picker`'s native iOS document picker | Done | ADR-06, 2026-08-03 |
| REQ-004 | Parse a picked CSV/JSON file with the `csv` package (main isolate) and call `upsertItem()` per row, wiring it into `_handleImport()` | Done | ADR-08, see loop-work@563c8ed |
| REQ-005 | Fix `_handleImport()` (`collection_list_screen.dart:71-75`): maps `row['importedId']` but no real export names a column `importedId`, so every row's unique key falls back to `''` and each upsert overwrites the last -- only the final row of any real import survives | Done | GATE C: Pass, see loop-work@4321c0b |
| REQ-006 | Add the 22 real `ShinyExport` fields as typed `CollectionItems` columns (drift schema migration), and add the shared string-to-type coercion step (`double`/`int`/`bool`/`DateTime.parse()`, plus the CSV literal-`"null"`-string check) between `parseImportFile()` and `upsertItem()` | Done | GATE C: Pass, see loop-work@3aaaa22 |
| REQ-007 | Wrap `_handleImport()`'s per-row `upsertItem()` loop (`collection_list_screen.dart:113-127`) in a `drift` `transaction()` -- an app backgrounded/killed mid-import currently leaves a partially-applied import with no atomicity guarantee | Done | GATE C: Pass, see loop-work@9abdf9f |
| REQ-008 | After `_handleImport()`'s existing upsert loop, delete any `CollectionItems` row whose `importedId` is absent from the just-imported set (`delete(collectionItems)..where(t.importedId.isNotIn(ids))`), inside the existing `transaction()`, so a re-import removes rows no longer present in the new file instead of accumulating them forever | Done | GATE C: Pass, see loop-work@03def45 |
| REQ-009 | `deleteMissingImportedIds()` (REQ-008) receives an empty ID list when `parseImportFile()` returns zero rows (empty or malformed import file), and `WHERE importedId NOT IN ()` matches every row -- wiping the entire collection instead of treating a zero-row parse as a signal to abort or warn | Done | GATE C: Pass, see loop-work@8585f73 |
| REQ-010 | `_handleImport()` has no `try`/`catch` around `await parseFile(path)` -- a `parseImportFile()` exception (malformed CSV/JSON) propagates uncaught instead of surfacing a SnackBar like the empty-parse (REQ-009) and cancelled-pick paths already do | Open | REQ-009 coverage gap, GATE C: gap found 2026-08-06. `blocked: held pending ADR-11 -- validation may reshape this fix's scope` |
