# Implementation

## Invariants

| Invariant | Description | Established by |
|---|---|---|
| Re-import idempotency | Re-importing the same source row must never duplicate a collection item -- `upsertItem()` upserts keyed on `importedId` (`onConflict: DoUpdate`, target `collectionItems.importedId`) | REQ-004 (ADR-08), `lib/database/database.dart:44-47`, exercised end-to-end at `test/widget_test.dart:104-125` |
| Atomic import | Import applies all rows or none -- `database.transaction()` wraps the per-row `upsertItem()` loop in `_handleImport()` | REQ-007, `lib/screens/collection_list_screen.dart:121-126`, exercised at `test/database_test.dart` |
| Re-import supersession | A row is hard-deleted if its `importedId` is absent from the current import's row set -- `deleteMissingImportedIds()` runs unconditionally after the upsert loop, inside the same transaction | REQ-008 (ADR-10), `lib/database/database.dart:96-101`, `lib/screens/collection_list_screen.dart:128-131`, exercised at `test/database_test.dart` |
| Malformed row refusal | Any row failing `importRowSchema` refuses the entire import before `database.transaction()` runs -- nothing is written | REQ-011 (ADR-11), `lib/import_schema.dart`, `lib/screens/collection_list_screen.dart:130-137`, exercised at `test/widget_test.dart` |
| Schema-version fail-fast | `AppDatabase.migration.onUpgrade` throws `UnsupportedSchemaVersionException` for any `from` not matched by the `from < 2`/`from < 3` branches, instead of silently no-op'ing | REQ-017 (ADR-07), `lib/database/database.dart:59-113`, exercised at `test/schema_version_fallback_test.dart` |
| Shared filter-input mechanism | `CollectionListScreen`, `ValueTrendScreen`, and `BestReturnsScreen` all filter via the same `SearchFilterBar` widget (search term + ad hoc clause builder), each persisting its own search term and clause list to `shared_preferences` keyed by `prefsKeyPrefix` -- no per-screen dropdown/param filter mechanism remains | REQ-034 (ADR-19, Option 1), `lib/widgets/search_filter_bar.dart`, exercised at `test/value_trend_screen_test.dart`, `test/best_returns_screen_test.dart`, `test/widget_test.dart` |
| Virtualized-list field state ownership | A stateful input widget placed inside a `ListView.builder`/`Sliver` item must own its editable state via an explicit controller/field on the parent `State`, not the child widget's own internal State -- an off-screen item's Element can be destroyed and rebuilt | REQ-033 (ADR-18), `lib/screens/collection_list_screen.dart:330-386`, exercised at `test/widget_test.dart` (REQ-033 search-field test) |
