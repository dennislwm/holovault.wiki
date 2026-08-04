# Deferred

Detailed specs for deferred work, with an "Add when" trigger naming the
condition that makes it live again.

## ADR-07 (deferred): stale-schema recovery

**Original question:** running holovault against a local database file left
over from before a schema-changing app update should fail clearly, not
crash with an opaque SQLite error or silently lose data. `AppDatabase`
(`/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:27`)
declares `schemaVersion => 1` with no `MigrationStrategy`/`onUpgrade`
defined -- a future version bump without a matching migration step would
leave an existing on-device database untouched, and the next mismatched
query would raise a raw SQLite error instead of a clear diagnosis.

**Why deferred, not decided now:** `schemaVersion` has never left `1` --
no schema-changing update has ever shipped, so there is no real second
schema to compare against, only a hypothetical one. `CollectionItems`
itself is still explicitly a proof-of-concept table (per its own comment,
`database.dart:7-10`), not a schema anyone has committed to evolving yet.
Per this wiki's own certainty test (GATE A already applies it to every
Deferred candidate): a trigger that has never fired is a genuine
contingency, not the system's normal operating mode. Three options were
named (do nothing, auto-migrate, detect-and-fail -- recommended, mirroring
pyholofoil's Accepted ADR-08), but choosing among them now risks designing
for a shape holovault's actual first schema change won't match.

**Add when:** holovault ships its first schema-changing update -- a
`schemaVersion` bump past `1`, or any change to `CollectionItems`' column
set -- giving the detect-and-fail mechanism a real second schema to
compare against, not a hypothetical one.

## Import record validation (was ADR-05, Rejected -- wrong artifact, not wrong content)

**Original question:** a malformed CSV/JSON import record (a renamed,
dropped, or export-format-drifted field) should fail loudly during import,
not silently produce a corrupt or partial `CollectionItems` row.
`13pyholofoil.wiki/decisions/adr-15-transform-input-validation.md`
(Accepted) hit this exact failure mode: `load_products()` derives its
expected shape from `records[0]` only, then `r.get(c)` silently resolves a
later record's missing key to `None`, corrupting a downstream keyed write
with no error and no signal.

**Why deferred, not decided now:** GATE A rejected ADR-05 for landing at
the wrong artifact, not wrong content -- holovault has no CSV/JSON
parsing/import code anywhere yet, so there is nothing for a validation
mechanism to attach to or be decided against. Two real Dart-side options
exist once import code is real: a `jsonschema`-equivalent (`json_schema`
on pub.dev, mirroring pyholofoil's chosen `jsonschema`), or a stdlib-only
presence check (mirroring pyholofoil's un-chosen fallback).

**Add when:** holovault's own CSV/JSON import/parsing code is proposed or
implemented.
