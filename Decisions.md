# Decisions

| ADR | Title | Status | Date |
|---|---|---|---|
| [ADR-01](decisions/adr-01-persistence-choice.md) | User wants imported CSV/JSON TCG collection data to persist locally between app launches and be efficiently browsable/searchable/sortable | Accepted | 2026-07-30 |
| [ADR-03](decisions/adr-03-override-schema-extension.md) | User wants to add and edit override fields on a collection item without altering the app's compile-time schema, and see those overrides merged transparently with the original imported data | Proposed | 2026-07-30 |
| [ADR-04](decisions/adr-04-mobile-browse-edit-ui.md) | User wants to browse collection items as a list on a mobile screen and edit any item's data or override fields via a detail screen with next/prev navigation, not a desktop-style data table | Accepted | 2026-07-30 |
| [ADR-06](decisions/adr-06-import-file-acquisition.md) | User wants to bring a CSV/JSON collection export file, sitting elsewhere on their iOS device, into holovault for import | Accepted | 2026-08-03 |
| [ADR-07](decisions/adr-07-stale-schema-recovery.md) | User wants running holovault against a local database file left over from before a schema-changing app update to fail clearly, not crash with an opaque SQLite error or silently lose data | Proposed | 2026-08-03 |
