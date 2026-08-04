# Implementation

## Invariants

| Invariant | Description | Established by |
|---|---|---|
| Re-import idempotency | Re-importing the same source row must never duplicate a collection item -- `upsertItem()` upserts keyed on `importedId` (`onConflict: DoUpdate`, target `collectionItems.importedId`) | REQ-004 (ADR-08), `lib/database/database.dart:44-47`, exercised end-to-end at `test/widget_test.dart:104-125` |
| Atomic import | Import applies all rows or none -- `database.transaction()` wraps the per-row `upsertItem()` loop in `_handleImport()` | REQ-007, `lib/screens/collection_list_screen.dart:121-126`, exercised at `test/database_test.dart` |
