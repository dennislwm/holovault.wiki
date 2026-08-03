# Deferred

Detailed specs for deferred work, with an "Add when" trigger naming the
condition that makes it live again.

## ADR-02 (deferred): re-import supersession semantics

**Original question:** re-importing a full, fresh collection export should
reflect cards that were sold/removed since the last import, not leave every
previously-imported row accumulating forever alongside the new ones.
`upsertItem` (`/Users/dennislwm/fx-git-pull/16holovault/lib/database/database.dart:32-49`)
only inserts or updates by `importedId`; nothing removes a row absent from
a newer import.

**Why deferred, not decided now:** three real options exist (full replace,
diff-based delete, soft-delete flag), but pyholofoil -- the closest
precedent for this exact problem domain -- has never actually solved it
either (its `id`-keyed upsert, per Accepted ADR-06, never deletes a row
absent from a newer import). Separately, pyholofoil has faced a
structurally identical orphaning problem once already, for config-declared
override columns rather than rows, and deliberately chose to accept the
orphaning rather than delete data (Rejected ADR-23: "the operator wants
override data to persist even after its column is removed from config,
for provenance and audit"). Deciding holovault's row-level equivalent now,
with no real precedent either way and no local per-row state of its own
yet at stake, would be deciding blind.

**Add when EITHER:**
- pyholofoil resolves this itself with an Accepted ADR (giving holovault a
  real mechanism to mirror instead of deciding blind), **OR**
- holovault accepts an ADR introducing a merged view of its own (analogous
  to pyholofoil's `products_merged`) whose scope itself must address
  orphaned columns or rows -- at which point the orphaning risk becomes
  concrete and decidable within that ADR's own terms, rather than
  speculative here.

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
