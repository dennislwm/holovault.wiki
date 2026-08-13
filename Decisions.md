# Decisions

| ADR | Title | Status | Date |
|---|---|---|---|
| [ADR-01](decisions/adr-01-persistence-choice.md) | User wants imported CSV/JSON TCG collection data to persist locally between app launches and be efficiently browsable/searchable/sortable | Accepted | 2026-07-30 |
| [ADR-03](decisions/adr-03-override-schema-extension.md) | User wants to add and edit override fields on a collection item without altering the app's compile-time schema, and see those overrides merged transparently with the original imported data | Accepted | 2026-07-30 |
| [ADR-04](decisions/adr-04-mobile-browse-edit-ui.md) | User wants to browse collection items as a list on a mobile screen and edit any item's data or override fields via a detail screen with next/prev navigation, not a desktop-style data table | Accepted | 2026-07-30 |
| [ADR-06](decisions/adr-06-import-file-acquisition.md) | User wants to bring a CSV/JSON collection export file, sitting elsewhere on their iOS device, into holovault for import | Accepted | 2026-08-03 |
| [ADR-07](decisions/adr-07-stale-schema-recovery.md) | User wants running holovault against a local database file from an unrecognized or mismatched schema to fail clearly, not crash with an opaque SQLite error or silently lose data | Accepted | 2026-08-11 |
| [ADR-08](decisions/adr-08-import-parse-persist.md) | User wants the rows in a picked CSV/JSON file to actually reach their collection, not stop at a resolved file path | Accepted | 2026-08-04 |
| [ADR-09](decisions/adr-09-real-collection-schema.md) | User wants an imported collection record's real fields (pricing, grading, set/product identity, catalog-lookup IDs) to actually persist, not be silently reduced to a three-column placeholder | Accepted | 2026-08-04 |
| [ADR-10](decisions/adr-10-reimport-supersession.md) | User wants a re-import of an updated collection export to remove or flag items that no longer appear in the new file, instead of leaving every previously-imported row accumulating forever | Accepted | 2026-08-06 |
| [ADR-11](decisions/adr-11-import-record-validation.md) | User wants a malformed CSV/JSON import record to fail loudly during import, not silently corrupt or crash on a partially imported collection item | Accepted | 2026-08-06 |
| [ADR-12](decisions/adr-12-collection-value-trend-visualization.md) | User wants to see their collection's value trend over time instead of only browsing a flat list | Accepted | 2026-08-06 |
| [ADR-13](decisions/adr-13-card-qr-scan-lookup.md) | User wants to scan a printed label/QR code on a physical card and have holovault jump straight to that card's collection entry, instead of manually searching or scrolling a list to find it | Rejected | 2026-08-10 |
| [ADR-14](decisions/adr-14-database-device-loss-recovery.md) | User wants holovault's local collection database to survive a lost, replaced, or wiped iOS device, not depend solely on whatever OS-level backup happens to be configured, with no in-app recovery path of its own | Rejected | 2026-08-12 |
| [ADR-15](decisions/adr-15-persistent-tab-navigation.md) | User wants Collection and Value trend to stay reachable as persistent tabs, not a one-off pushed screen that tears down on back-navigation | Accepted | 2026-08-13 |
| [ADR-16](decisions/adr-16-annualized-return-ranking.md) | User wants to see which collection items delivered the best annualized return, not only a cumulative value trend with no way to identify top performers | Accepted | 2026-08-13 |
| [ADR-17](decisions/adr-17-collection-composition-breakdown.md) | User wants to see their collection's composition split by category, not only a flat list, a value trend, or a per-item return ranking | Accepted | 2026-08-13 |
| [ADR-18](decisions/adr-18-ad-hoc-collection-search.md) | User wants to search their collection by an ad hoc, never-before-typed criterion, not be limited to whatever fixed filter chips a developer has already built for a different screen | Accepted | 2026-08-13 |
| [ADR-19](decisions/adr-19-unify-filter-input-across-tabs.md) | User wants the same filter interface everywhere in the app, not a different input mechanism on every tab for equivalent criteria | Proposed | 2026-08-13 |
