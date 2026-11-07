# Conventions

Code-level and implementation decisions with a reason someone could re-litigate. Static reference -- not covered by `triage`.

| Convention | Reason |
|---|---|
| UI-touching ADRs get a mockup committed to `mockups/`, cited in References. | Confirmed useful for ADR-04's GATE B review -- a visual layout reference catches issues text alone doesn't (e.g. actual spacing, real screen-width constraints). Not GATE-A-enforced; the verifier only checks for and reports one's absence, per this wiki's Mockup-check line in `agents/holovault-verifier.md`. |
| ADR-12's value-trend filter uses `DropdownButton` per field, not the original dialog+chip picker. | User-requested widget swap, single native Material widget in place of a `SimpleDialog` + `ActionChip`/`Chip` combo -- no schema/behavior change, so it stayed an implementation detail rather than reopening ADR-12. Selection now auto-persists on change; the old explicit "Save this filter" step was dropped as redundant. |
| Shared test setup lives in one shared test helper file: a fixture class only where it owns state or a lifecycle, otherwise a top-level function; a near-duplicate helper is extended with a parameter, not copied. | 2026-11-07 test refactor: the same helper had been copied into several test files and setUp blocks repeated per file, so a change meant editing every copy; collapsing them took the suite from 4,564 to 3,938 lines. Graded by GATE C ladder rung 5 in `.claude/loop.md`, non-blocking. |
