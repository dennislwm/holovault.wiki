# Conventions

Code-level and implementation decisions with a reason someone could re-litigate. Static reference -- not covered by `triage`.

| Convention | Reason |
|---|---|
| UI-touching ADRs get a mockup committed to `mockups/`, cited in References. | Confirmed useful for ADR-04's GATE B review -- a visual layout reference catches issues text alone doesn't (e.g. actual spacing, real screen-width constraints). Not GATE-A-enforced; the verifier only checks for and reports one's absence, per this wiki's Mockup-check line in `agents/holovault-verifier.md`. |
