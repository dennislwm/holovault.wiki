# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-001 | Persist collection items locally via `drift`/`drift native`, surviving app restarts | Done | ADR-01, 2026-07-30 |
| REQ-002 | Browse items as a reactive list (`ListView.builder`+`StreamBuilder`), edit via `flutter_form_builder` detail screen with `PageView` next/prev | Done | ADR-04, 2026-07-30 |
| REQ-003 | Acquire a CSV/JSON file via `file_picker`'s native iOS document picker | Done | ADR-06, 2026-08-03 |
| REQ-004 | Parse a picked CSV/JSON file with the `csv` package (main isolate) and call `upsertItem()` per row, wiring it into `_handleImport()` | Done | ADR-08, see loop-work@563c8ed |
| REQ-005 | Fix `_handleImport()` (`collection_list_screen.dart:71-75`): maps `row['importedId']` but no real export names a column `importedId`, so every row's unique key falls back to `''` and each upsert overwrites the last -- only the final row of any real import survives | Open | DEFECT GATE: CONFIRMED, discovery tick 2026-08-04T08:04:37Z. Loop-surfaced. |
