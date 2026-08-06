---
status: Approved
date: 2026-08-06
deciders: dennislwm
---

# User wants a malformed CSV/JSON import record to fail loudly during import, not silently corrupt or crash on a partially imported collection item

## Context and Problem Statement

`_rowToCompanion()` (`lib/screens/collection_list_screen.dart:60-97`) coerces
each parsed row's already-stringified values into `CollectionItems`' typed
columns via `int.parse()`/`double.parse()`/`bool.parse()`/`DateTime.parse()`
(lines 76-94) -- called per-row inside `database.transaction()` in
`_handleImport()`'s upsert loop. A row with a malformed value (e.g.
`quantity: "abc"`, an export-format drift, a corrupted field) throws
uncaught. The transaction rolls back (REQ-007's atomicity invariant holds,
no partial write survives), but the exception propagates out of
`_handleImport()` with no user-facing message -- unlike the cancel
(`path == null`) and empty-parse (REQ-009) paths, which both show a
`SnackBar`.

Previously parked in `Deferred.md` as "Import record validation (was ADR-05,
Rejected -- wrong artifact, not wrong content)," deferred specifically
because holovault had no CSV/JSON import code at all to attach a validator
to. That trigger has since fired: REQ-004 through REQ-009 built real
import/parse/coerce logic, and REQ-010 (open) covers only `parseFile()`
throwing, not this separate coercion throw site.

## Decision Drivers

* `lib/screens/collection_list_screen.dart:76-94` -- read directly: the
  coercion calls have no surrounding validation or try/catch.
* `13pyholofoil.wiki/decisions/adr-15-transform-input-validation.md`
  (Accepted, 2026-07-25) -- the closest precedent for this exact problem
  domain, hit the same failure shape (a malformed/missing field silently
  corrupting a downstream write) and chose Option 2 (`jsonschema`) over its
  own stdlib recommendation, an explicit operator override.
* `13pyholofoil/Pipfile` -- confirmed `jsonschema==4.26.0` is the real,
  implemented dependency there, not hypothetical.
* https://pub.dev/packages/json_schema -- verified via WebFetch: v5.2.2,
  191k downloads, 115 pub points. API: `JsonSchema.create(schemaMap)` then
  `.validate(instance)`, supports native Dart `Map`/`List`/`String`/`bool`/
  `num`/`int` instances directly -- the direct Dart equivalent of Python's
  `jsonschema`.
* `pubspec.yaml:9-17` -- confirmed no validation package is a dependency
  today. The gap is real, not hypothetical.
* `Deferred.md` (Import record validation entry, removed by this ADR's
  proposal) -- the two options it already named without deciding.

## Considered Options

* Option 1: `json_schema` (pub.dev) -- define a declarative schema (e.g.
  `import_schema.json`), validate each parsed row against it before
  `_rowToCompanion()` runs, refuse the row (or the whole import) with a
  named field/reason on failure. Mirrors pyholofoil's own Accepted
  mechanism directly -- same config-over-code shape, real Dart equivalent
  already verified.
* Option 2: stdlib-only presence/type check -- a hand-rolled function
  asserting each row's expected keys are present and its numeric/bool/date
  fields parse cleanly, raising a clear "row N, field X" error before the
  unguarded `int.parse()` etc. run. Zero new dependency, covers exactly the
  demonstrated failure and nothing more -- pyholofoil's own un-chosen
  fallback.
* Option 3: Status quo -- rely on a REQ-010-style try/catch around the
  whole import to surface a generic SnackBar instead of an uncaught crash.
  Doesn't prevent the throw, only turns a crash into a message, and can't
  name which row or field failed.

## Decision Outcome

**Option 1: `json_schema`.** GATE B Accepted, 2026-08-06 -- overriding this
ADR's own ponytail-driven recommendation (Option 2, stdlib-only), an
explicit operator call, same shape as pyholofoil's own ADR-15 override.
Holovault has no existing config-over-code convention to match (unlike
ADR-15's `sensitive_fields.json`/`datasette.yaml` precedent) -- this
Accept knowingly introduces that pattern to holovault, not extends one
already there.

### Consequences

* Good (Option 1), because it directly mirrors pyholofoil's own Accepted
  precedent for the identical problem, with a real Dart equivalent already
  verified on pub.dev.
* Good (Option 1), because a declarative schema gives headroom for
  multiple valid record shapes (`oneOf`/`anyOf`) without a rewrite, same
  benefit pyholofoil's Consequences named for its own Option 2.
* Bad (Option 1), because it adds a new runtime dependency and a new
  schema file for capability (type/format validation) broader than today's
  only demonstrated need (malformed numeric/bool/date fields).
* Good (Option 2), because it needs no new dependency and stays scoped to
  exactly the demonstrated failure.
* Neutral, because this ADR's outcome would also close the coercion half
  of REQ-010's neighboring gap (an uncaught `parseFile()` exception is a
  separate call site, unaffected either way).

## References

`13pyholofoil.wiki/decisions/adr-15-transform-input-validation.md`;
`13pyholofoil/Pipfile`; `Deferred.md` (entry removed by this proposal);
[json_schema on pub.dev](https://pub.dev/packages/json_schema).
