---
status: Approved
date: 2026-11-21
deciders: dennislwm
---

**Notes:** GATE A: run 1 Revise (Option 1 broke the Re-import supersession invariant without naming it and left out a PriceCharting-scoped delete; the title promised no wipe and no double-count, which no option delivers; the dedupe driver was stated more absolutely than the evidence supports). Revised once in the same tick; run 2 Pass, with two non-blocking notes applied (the 32-hex claim scoped to the sample file, the lost override values stated). Revised again on 2026-11-21 at the operator's request: a data-quality driver (value fragmentation across and within both files), a Field analysis section, normalisation stated for every option, Option 2 reframed as a separate table with the Shiny columns, and Jev row M re-run. GATE A run 3: Pass, no blocking findings; its non-blocking notes applied (the 8-of-30 count corrected from 11, two Unverified entries added). Rewritten after the operator settled the mapping rules; GATE A run 4: Revise (a linked-products count that was a row count, and an entry-point menu item named while the record said no widget was named); both fixed (12 products, 28 rows; entry point left to the REQ) with the non-blocking notes applied (25 of 30 prefix, value per unit, grades skip the Shiny-row step). GATE A run 5: Pass, no blocking findings; the REQ that picks the entry point must carry a mock. GATE B: Accept, Option 2, by the operator on 2026-11-21; the reason was not stated, so none is recorded here. Filed as REQ-060. blocked: waiting for PriceCharting entries in the authoritative set and grade lookup tables, which are owned outside this repo; implement only when they exist. Drafted by the loop from an inbox RESEARCH brief (PriceCharting CSV import). No pyholofoil ADR and no radar blip drove it. Numbered 26 because `Requirements.md` REQ-055 cites a withdrawn ADR-25 and that number is not reused. No new widget is named by this record, so no mock was built; where an import is started from is left to the REQ.

# User wants to bring a PriceCharting collection CSV into holovault and browse it in every existing tab, search and filter, next to the Shiny data

## Context and Problem Statement

The user holds a PriceCharting collection export, `13pytcgbrowser/app/data/collection_20261120.csv`, next to the Shiny export holovault already imports. They want its rows to appear in the same list, sorted, filtered and searched like Shiny rows.

Hard constraints from the brief: the existing Shiny JSON import must work with no changes, the change must be backward compatible, and PriceCharting rows must work with the existing tabs, search and filter. Soft rule: prefer that importing one source does not override or delete the other, but an override is a valid candidate if it clearly reduces complexity, and a candidate that relies on it must state what is overridden or lost, and when.

What exists today, read directly from the code on `loop-work`:

* **The importer already reads CSV, and only by Shiny column names.** `parseImportFile` (`lib/screens/collection_list_screen.dart:40-60`) takes `.csv` or `.json` and keys each row by the file's own header. `_rowToCompanion` (line 73 on) reads `id`, `product_name`, `value_total`, `paid_total`, `date_added` and the other Shiny names, and coerces a missing `id` or `product_name` to `''` (lines 82-83).
* **A re-import is a full snapshot of one source.** `_handleImport` (lines 222-245) validates each row, upserts every row, then calls `deleteMissingImportedIds` with the file's ids, all in one transaction, then reports `rows.length`. The upsert key is `importedId` (`lib/database/database.dart:278-283`). The delete removes every row whose `importedId` is not in the set, with no source scoping (`database.dart:403-407`). ADR-10 chose this on the premise that the file is the whole inventory from one source.
* **The row schema requires nothing.** `importRowSchema` (`lib/import_schema.dart:21-32`) lists seven properties as patterns and no `required` list, so a row with none of them passes.
* **Category is not stored.** `collectionDistribution` (`lib/collection_search.dart:459-470`) derives it at read time: `rarity == 'Sealed'` gives Sealed, else `gradeType == 'Ungraded'` gives Ungraded, else Graded (ADR-17).
* **Money display.** The distribution card sums `valueTotal` with no currency check and prints a hard-coded `$` (`collection_list_screen.dart:162-166`).
* Drift `schemaVersion` is 5 (`database.dart:85`).

What the sample PriceCharting file holds (counted with jq on the whole file, 140 data rows): 73 distinct `id` and 140 distinct `grading-cert-id`. `id` is the product id and repeats, `grading-cert-id` is unique per slab. Per the discovery agent's full read: every row is a slab (`include-string` "PSA 10" about 137 rows, "Graded 9" 2 rows with company PSA, "CGC 10 Pristine" 1 row), `condition-string` is always "Normal wear", `quantity` is 1, `sku` is empty, and about a dozen `notes` cells are quoted and contain commas. Prices are in pennies. In `ShinyExport-20261031.json` (354 rows, jq), 53 of the 73 PriceCharting product ids equal some Shiny row's `pricecharting_id`.

## Decision Drivers

* **The upsert key cannot be `id`.** 140 rows would collapse to 73, last row winning, and the import message would still say 140 (line 244 reports `rows.length`). `grading-cert-id` is unique per row, so it is the only usable key. The key is `pc:` plus the grading company plus the cert (`pc:PSA:141352396`), because two companies issue certificate numbers independently (PSA certs here are 8 or 9 digits, the one CGC cert 10). A Shiny `id` is a 32-hex string in all 354 rows of the one sample file (jq; the Shiny format itself is not checked), so a prefixed key does not collide with it there.
* **A wrong-shaped file already imports silently.** A PriceCharting CSV fed to today's importer passes validation (no required field, no header the schema knows), is stored as one row per product id with `name` `''`, and the delete step then removes every Shiny row. Read from the code, not run. This is the failure every option must avoid, and it exists whether or not this ADR is accepted (filed as REQ-058).
* **Any shared-table import that keeps ADR-10's delete wipes the other source.** The Shiny import, unchanged, deletes every row it did not just import, PriceCharting rows included. This is a loss of a whole source, not a field-level overwrite. No Shiny row is overwritten by a PriceCharting row, because the keys cannot collide.
* **Category maps without a new column.** Setting `gradeType` to the grading company (`PSA` or `CGC`) puts every slab in Graded through the final branch. No sample row maps to Sealed or Ungraded, and what `include-string` holds for a raw or sealed PriceCharting row is unverified.
* **Pennies.** `validateRow` accepts any integer string as a decimal (`_decimalPattern` allows no fraction part), so raw `"10999"` passes and would store 10,999 dollars, not 109.99. The divide by 100 must be explicit in the mapping, with a test.
* **Empty cells.** The CSV reader returns `""` for an empty cell and the numeric patterns reject `""`, so one empty numeric cell refuses the whole import (lines 222-229) unless the mapping turns it into null. Read, not run.
* **Currency.** The PriceCharting file carries no currency. The operator decided that `valueCurrency` and `paidCurrency` are both USD. For value the data fits: across 109 linked PSA 10 rows, Shiny's SGD `value_per_unit` divided by the PriceCharting price averages 1.34 (range 1.13 to 2.39), about a USD to SGD rate, which is not proof. For cost it does not fit: the `notes` cells hold amounts in S$ and in JPY, and the ratio to Shiny's paid amount has no single factor (0.1 to 5.9), so some paid values will carry a wrong USD label. The card sums and labels `$` regardless (see Context) and every Shiny row has `value_currency` SGD, so USD rows add into the same total (REQ-059, not fixed by any option).
* **Cross-source duplicates.** The same slab can be in both files and no option dedupes it, so it appears twice and counts twice in the distribution. A partial match key exists: 317 of the 354 Shiny rows carry a real `pricecharting_id` (the other 37 hold the text "null", 36 of them sealed products), plus `grade_type` and `grade_subtype`, and a PriceCharting row has a product id, a grading company and a grade. Matching on those could not tell two slabs of the same product and grade from one slab, and the Shiny sample has no certificate id field, so it is a heuristic, not designed here and not claimed to work. It would be its own REQ. The product id link below is used only for product-level fields, never to decide that two rows are the same slab.
* **The Re-import supersession invariant.** `Implementation.md` records: a row is hard-deleted if its `importedId` is absent from the current import's row set, with `deleteMissingImportedIds()` run after the upsert loop in the same transaction. The same file records Atomic import (one `transaction()`) and Malformed row refusal (validate every row before the transaction, write nothing on a failure). A second source puts the "current import's row set" premise of ADR-10 under strain. Any new import path must keep the last two as they are.
* **Values fragment across and within the two files (data quality).** The same thing is spelled differently, so a filter, a sort or a total sees two values where there is one. The operator wants high data quality, so this is a driver for every option, not a side effect. Measured over every column of both files (see Field analysis): 0 of 30 PriceCharting set names equal a Shiny set name; grade text differs ("PSA 10" against "10 GEM-MT"); PriceCharting puts the card number in the product name where Shiny uses `discriminator`; and a name match alone fails (it would send the Japanese 151 set to the English one, see Key link). Every option applies the same mapping rules, in a fixed order: a Shiny row with the same product id, else a lookup table from an authoritative source, else the value as PriceCharting printed it (grades skip the first step, because a grade belongs to one slab). The Shiny import cannot change, so Shiny's own variants (for example "Art Rare" and "Art Rare (AR)") stay in every option unless a read-time derived field in the ADR-24 pattern is added later. "Pokémon GO" and "Pokemon Go" are not variants: the set file gives them different tcgdex ids and languages, so they are two sets.
* **Which date drives annualized return.** `dateAdded` feeds the return ranking and the file has `date-entered` and `date-purchased`. Decided by the operator: `date-purchased`, falling back to `date-entered` if empty, stored as a timestamp at midnight (`T00:00:00.000`, a time the file does not hold; Shiny's stamps carry a time and no zone). `date-purchased` is never empty in the 140 rows and is the more spread out (32 rows share one `date-entered`). Shiny's `date_added` matched neither PriceCharting date in 104 of 110 linked rows, so which one Shiny means is not known.

## Field analysis

Every column of both files was read, in one session, with `sqlite3` on a scratch database loaded from `ShinyExport-20261031.json` (354 rows) and `collection_20261120.csv` (140 rows). Counts are distinct values. "Same" means equal under a stated rule; "cannot tell" means no rule decides it.

| Shiny field / PriceCharting field | Distinct (Shiny / PC) | Finding |
|---|---|---|
| `set_name` / `console-name` | 101 / 30 | 0 of 30 PC names equal a Shiny name as printed. 25 of the 30 PC names start with "Pokemon Japanese " ("VSTAR Universe" against "Pokemon Japanese VSTAR Universe"). Linked by product id (see Key link), PC names map to Shiny names that a name rule would miss: "Pokemon Japanese Scarlet & Violet 151" to "Pokémon Card 151" (Shiny also has "Scarlet & Violet 151", the English set, 4 rows), "Terastal Festival" to "Terastal Festival ex", "Go" to "Pokémon GO", "SVG Special Set" to "SVG Special Deck Set", "PokeKyun Collection" to "PokéKyun Collection". PC "Promo" (22 rows over two names) maps by card to four different Shiny promo sets. Shiny's "Pokémon GO" (ja) and "Pokemon Go" (en) are two sets, not spellings. |
| `grade_subtype` / `include-string` | 5 / 3 | Same grade, different text. Shiny: "10 GEM-MT" (142 rows), "9 MINT", "8 NM-MT", "7 NM" (2 each), plus "Near Mint" (206 rows, ungraded condition). PC: "PSA 10" (137), "Graded 9" (2), "CGC 10 Pristine" (1). |
| `grade_type` / `grading-company` | 2 / 2 | Shiny: Ungraded 206, PSA 148. PC: PSA 139, CGC 1. CGC has no Shiny value; Ungraded has no PC value. |
| `product_name` / `product-name` | 264 / 73 | PC embeds the number ("Mew #183", 125 of 140 rows); none of Shiny's 354 names contains "#". With the number stripped, 37 of 50 distinct PC base names equal a Shiny name case-insensitively. Of the other 13, variants seen: "Pikachu & Zekrom GX" against "Pikachu & Zekrom-GX", "Snorlax GX" against "Snorlax-GX", "Mega Lucario ex" against "Mega Lucario", "Mega Venusaur ex" against "Mega Venusaur" or "M Venusaur-EX" (whether the last is the same card is cannot tell). |
| `discriminator` | 191 / none | Shiny prints "267/S-P", "365/SM-P", "044". PC has the number only, with no set total. |
| `date_added` / `date-entered`, `date-purchased` | 354 / 31 and 58 | Shiny: ISO timestamp with milliseconds. PC: date only, and two dates. |
| `rarity` | 24 / none | PC has no rarity. All 140 PC rows would be blank. Inside Shiny: "Art Rare" against "Art Rare (AR)"; "Special Art Rare" against "Special Illustration Rare" (cannot tell). |
| `group_name` / `folder` | 1 / 2 | Shiny: "Primary" in all rows. PC: "BG POKEMON SLABS" (79), "BG HIGH CONVICTION" (61). Different concepts; no column holds `folder` today. |
| `value_currency`, `paid_currency` | SGD in all 354 / none | PC has no currency. Not a spelling variant; see REQ-059. |
| `brand_name` | "Pokemon" in all 354 / none | PC has no brand column. Copied from a linked Shiny row, else empty. |
| `condition-id` (PC) | 3 | Maps one to one to `include-string` in this file (7 is PSA 10, 5 is Graded 9, 19 is CGC 10 Pristine). It repeats the grade and adds nothing to fragment. |

Not subject to fragmenting: `condition-string` (one value), `sku` (empty), `quantity` (PC always 1), `group_wishlist` and `tag` (constant or empty in Shiny), numeric money columns (the pennies driver covers them), and the ids `id`, `tcgplayer_id` and `doubleholo_id` (Shiny only). `pricecharting_id` is the one shared id. `notes` (PC, 47 distinct) is free text and was not analysed value by value.

**Key link (product id).**

* 53 of the 73 PC product ids (110 of 140 rows) equal a real Shiny `pricecharting_id`. 317 of the 354 Shiny rows hold a real id; the other 37 hold the text "null" (36 sealed products, 1 graded Mewtwo V), which never links. Real Shiny ids: 287 distinct, 30 with several rows, 0 with conflicting name, set, discriminator, rarity or ids. No linked product maps to more than one Shiny set.
* Product-level fields are stable across a product's Shiny rows; grade is not. 12 of the 53 linked products have more than one distinct Shiny grade (grade type plus subtype; those products carry 28 of the 110 linked rows), and 24 of the 109 linked PSA 10 rows link to a product that also has an Ungraded Shiny row. A grade therefore cannot be copied from a linked row.
* Two `notes` cells say "Self-graded": `N's Zoroark ex #286` ("PSA 10") and `Charizard ex #234` ("Graded 9"). What the note means is not known.
* The authoritative set file, `13pyholostatic/data/set_language.json` (built from tcgdex and artofpkm), has 102 aliases, all for `shiny` (74 exact, 28 model picks), and tcgdex ids for 88 of 101 sets. It has no PriceCharting alias. Of the 30 PC set names: 13 have a Shiny alias with an exact link, 3 more (151, Terastal Festival, GO) through the product id, promo by card, 6 only a model pick (Mega Dream ex, Miracle Twins, Super Electric Breaker, Tag All Stars, SVG Special Deck Set, PokéKyun Collection), and 6 are not in the file (Old Maid, 25th Anniversary Promo, Chinese Gem Pack, Explosive Walker, Fusion Arts, Start Deck 100 Battle Collection).
* No PC row has an empty grading company. 206 of 354 Shiny rows are Ungraded (80 raw cards, 126 sealed products), so a later PriceCharting file may hold such rows.

## Considered Options

Each option was judged with Jev row M, once per option: is it a distinct mechanism that solves the problem, not the status quo or a no-op. The discovery agent's first scores were Option 1 0.90, Option 2 0.73, Option 3 0.49. After the data-quality driver was added, this tick re-judged all three with the normalisation mechanism written into each description: Option 1 0.88, Option 2 0.94, Option 3 0.94. All three now count toward the two-option minimum. Option 3 rose from 0.49 because its description changed, not its build-step and wipe problems: the question is whether it is a distinct mechanism, not a good one. Scores move with the wording; read them as a threshold test, not a ranking. The first set was not reproduced.

**Mapping rules, common to all options (settled with the operator on 2026-11-21).** Each option below states only where they run.

* **Key link (K):** a Shiny row whose `pricecharting_id` equals the PriceCharting product id. The text "null", an empty value or a missing id never links. If several Shiny rows share the id and disagree on a product-level field, there is no link. K copies `productName`, `discriminator`, `setName`, `brandName`, `rarity`, `tcgplayerId` and `doubleholoId`, and a copied "null" is stored as empty. K never copies grade, value, cost, date, quantity or group, which belong to one slab.
* **Products:** K, else PriceCharting's `product-name` verbatim (the "#number" stays in the name) with an empty discriminator.
* **Sets:** K, else the set table, else PriceCharting's `console-name` as printed.
* **Grades:** the grade table (company and printed text to `gradeType` and `gradeSubtype`), else the printed `grading-company` and `include-string`. No Shiny-row step. A note such as "Self-graded" does not change the mapping. A row with an empty grading company is stored with an empty `gradeType` and listed in the import summary; the distribution counts it as Graded (`collection_search.dart:462-466`).
* **Tables:** the set table and the grade table come from authoritative sources (tcgdex and the graders' published scales) and are built and maintained by their owner outside this record. This record fixes only what the importer reads, and that the tables arrive through the file dialogs, validated whole-file, as ADR-24 does. Until entries exist, printed values are stored.
* **Other columns:** `importedId` is `pc:<company>:<cert>` and `pricechartingId` is the product id. `price-in-pennies` and `cost-basis-in-pennies` are divided by 100 and treated as per-unit amounts (quantity is 1 in every row, so the total equals the unit amount; untested above 1). `valueCurrency` and `paidCurrency` are USD. `dateAdded` is as in Decision Drivers. `folder` goes to `groupName` and `notes` to `extra`, both as printed (an empty cell stays empty). `rarity` comes from K, else empty. An empty numeric or date cell becomes null. `condition-string`, `condition-id` and `sku` are not stored.
* **Entry point (left to the REQ):** the candidate is a second menu item for PriceCharting files, like the existing overflow-menu items of ADR-23 and ADR-24, with the existing Shiny import untouched (Jev 0.97 against detecting the PriceCharting header in the existing import). No mock was built here; the REQ that picks the entry point must carry one.
* **Order:** a PriceCharting row keeps the mapping it got when imported. Importing Shiny afterwards does not re-map it; a re-import of the CSV does.

### Option 1: a new CSV import into the existing `collection_items` table, keyed on `grading-cert-id`, with a delete scoped to its own rows

Add an import path for the PriceCharting header, mapped to the existing columns (`importedId` as `pc:<company>:<cert>`, then the mapping rules above). Reuse the existing `csv` reader. After the upserts, delete only rows whose `importedId` starts with `pc:` and is absent from the file, through a new delete function next to `deleteMissingImportedIds`; the existing function and the Shiny import are not touched. The path validates every row before the transaction and writes in one transaction, refuses an empty file as `_handleImport` does (line 216), so Atomic import and Malformed row refusal hold for it.

* Mapping: runs in the app importer on each row before writing, reading the Shiny rows from the database (K) and the tables imported through the file dialogs. A PriceCharting file imported before Shiny keeps printed values until re-imported.
* Good: no schema bump, no view change, no migration. Every list, filter and search reads the same rows and columns, so they work as they are.
* Good: the Shiny import function stays exactly as it is, which meets the hard constraint literally.
* Good: a slab removed from the PriceCharting file is removed on the next PriceCharting import, so ADR-10's rule holds per source.
* Bad (override, one way): a Shiny import deletes every `pc:` row, because the Shiny delete is unscoped. Lost: all PriceCharting rows, until the user re-imports the CSV. A PriceCharting import never touches a Shiny row.
* Bad: this narrows the Re-import supersession invariant, which today has one rule for the whole table (see Decision Outcome). Nothing but the id prefix says which source a row came from; a source column would be a version 6 migration, and making the Shiny delete source-scoped would change the Shiny import.
* Bad: a new delete function and its tests, including one that a Shiny row whose id happens to start with `pc:` is not deleted (a Shiny id is 32 hex characters, so it cannot, per jq on the sample).

### Option 2: a separate drift table for PriceCharting rows, with the same columns as the Shiny table and `mergedItems` redefined to read both

Create a table of its own with the same columns as `collectionItems`. The app importer maps each CSV row through the mapping layer into those Shiny columns (the table in Field analysis) and writes it there; redefine the `mergedItems` view (generated by `tool/generate_overrides_schema.dart`) as a union of the two tables, each left-joined to the overrides, so every tab reads one value space. PriceCharting ids keep a prefix, because the overrides table joins on `importedId` alone and a collision across the two tables would attach one row's overrides to another.

* Mapping: as Option 1 (K reads the Shiny table), so the union view needs no per-field logic.
* Good: both sources survive every import, in either order. The Shiny import and its delete are untouched and only ever see their own table.
* Good: keys cannot collide, and each source keeps its own delete rule. The Re-import supersession rule holds literally for each table, so no invariant changes. Atomic import and Malformed row refusal must be kept by the new path as in Option 1.
* Bad: a schema version 6 migration with its test, a regenerated view, and a change to everything that reads `collectionItems` directly instead of the view.
* Bad: whether a drift view can read two tables as a union is unverified. The drift views page the agent fetched shows only joins. A raw SQL view is the fallback and is drift-opaque.
* Bad: more code than Option 1 for a gain (no wipe) the soft rule says may be given up if it reduces complexity.

### Option 3: convert the PriceCharting CSV to a Shiny-shaped JSON file at build time

A Dart script under `tool/` (the pattern `tool/generate_overrides_schema.dart` already sets) maps the CSV through the mapping layer and writes a JSON file in the Shiny shape, and the unchanged importer reads it.

* Mapping: the script applies the rules at build time, reading the Shiny JSON for K and the table files from disk. The converted file can be read before it is imported, and an unmapped value can fail the build. Notes go in the file's `extra` key, which `_rowToCompanion` reads (line 84); whether `importRowSchema` accepts that key was not checked. The entry point is the existing import, with no second menu item.
* Good: the Shiny import and the app code stay untouched.
* Bad: the unchanged importer treats the converted file as a full snapshot, so importing it deletes every Shiny row, and importing Shiny deletes every converted row. This wipes in both directions and cannot be avoided without changing the importer. The only way round, one combined file built from both sources and regenerated on every change, was not judged by Jev and turns two imports into one.
* Bad: a build step the user must run on a Mac before the file can reach the phone.

## Decision Outcome

Chosen option: **Option 2**. GATE B: Accept, by the operator on 2026-11-21; the reason was not stated, so none is recorded here. The ponytail ladder winner, labelled for the human gate, was **Option 1**, on rung 2 (already in this codebase). The table, the view, the `csv` reader and the validation all exist, and it needs no schema change. Option 2 is the choice if losing PriceCharting rows on a Shiny import is not acceptable. Option 3 gives the best normalisation gate (the converted file is readable before import and an unmapped value can fail the build) but it needs a build step and wipes in both directions, so it is still the weakest on persistence and reliability. The normalisation driver does not separate the three: the same mapping layer serves all of them and they differ only in where it runs (the app importer for Options 1 and 2, a build script for Option 3).

**Invariants: none broken by the chosen Option 2; ADR-10 stays Accepted.** For the record, Option 1 alone would have superseded ADR-10 -- Re-import supersession, narrowed from "absent from the current import's row set" to "absent from the current import's row set, among the rows of the same source". Why Option 1 would change it: ADR-10 assumed one source snapshot. With two sources, an unscoped delete in the new import would wipe the Shiny rows, and no delete would leave removed PriceCharting slabs forever. The alternative proposed is the prefix-scoped delete above. The Shiny import keeps the old unscoped rule, which is why Shiny still wipes `pc:` rows: the hard constraint forbids changing it. Option 2 was chosen, so ADR-10 and its `Implementation.md` entry are not changed.

What accepting Option 1 means for the soft rule, stated as the brief asks:

* **Overridden or lost:** every PriceCharting row, when any Shiny import runs, and until the CSV is imported again.
* **Not lost:** Shiny rows are never changed by a PriceCharting import.
* **Order:** PriceCharting after Shiny leaves all Shiny rows in place. Shiny after PriceCharting wipes the PriceCharting rows.

For the chosen Option 2 neither source overrides the other: each import touches only its own table.

Open for the REQ if an option is accepted: the entry and file formats that the owner of each lookup table provides; what a raw or sealed PriceCharting row holds (the file has none, so an empty grading company is only listed); per-unit price and cost above quantity 1; and whether a re-import overwrites text typed into `extra` (untested).
## Consequences

* Good (any option): the 140 rows reach every tab, filter and search, with category derived and no new column for it.
* Good (any option): PriceCharting rows linked to a Shiny row (110 of 140) take Shiny's set, name and discriminator, so those filters do not split on the spellings measured in Field analysis. Grades come from the grade table once it has entries.
* Bad (any option): a row with no Shiny link and no table entry keeps PriceCharting's printed values. 30 of 140 rows have no linked Shiny row today, and until the tables' owner adds entries all 30 keep a printed set name and all 137 PSA 10 rows keep "PSA 10" instead of "10 GEM-MT". Shiny's own variants ("Art Rare" and "Art Rare (AR)") stay. Rarity comes only from a linked Shiny row. Both currencies are labelled USD although some cost amounts are S$ or JPY.
* Bad (any option): a slab in both sources appears twice and counts twice; money in an unknown currency shares one total (REQ-059).
* Bad (any option): the existing importer's wrong-shape acceptance (REQ-058) stays a hazard until fixed. A new import path does not close it for the old one.
* Good (Option 1): smallest diff, no migration, removed PriceCharting slabs leave on the next import. Bad: the one-way wipe, and a narrowed invariant.
* Good (Option 2): both sources survive. Bad: a version 6 migration, a regenerated view, an unverified union.
* Bad (Option 3): two-way wipe and a build step.

## Unverified

* The Jev row M scores (0.90, 0.73, 0.49) are the discovery agent's output; the tick did not reproduce them. The re-judged scores (0.88, 0.94, 0.94) were run once each in this session and move with the wording of the state.
* Field analysis: counts are from `sqlite3` on a scratch database loaded from the two files, run in the session that revised this record. They are one run, not rerun by a second reader. Whether a value pair counts as "the same" is a judgement for the cases marked cannot tell.
* The set file (`13pyholostatic/data/set_language.json`) was read here, not the tcgdex or artofpkm sources behind it: its tcgdex ids and languages are taken as given. It has no PriceCharting entries yet. The grader scales behind the grade table (PSA, CGC) were not fetched; the label "10 GEM-MT" comes from Shiny's rows.
* What "Self-graded" in two `notes` cells means (an own estimate, or a card submitted to PSA by the owner) is not known; the mapping ignores it.
* Whether the Shiny JSON shape can carry a printed-value field the way `extra` does (Option 3), and how the set filter is wired to `setName` (whether a derived field can replace it without a new branch): neither was read.
* Whether a unioned view keeps the existing watch streams refreshing when the second table is written: not tested.
* Option 2's cost beyond the view: references to `collectionItems` also sit in `tool/generate_overrides_schema.dart` and several test files (GATE A run 3 grep); they were not counted or read here.
* The Field analysis intro says every column was read; `notes` (47 distinct, free text) was not analysed value by value.
* `lib/database/overrides_schema.dart:19-60`: the GATE A verifier read it and confirms `mergedItems` is a drift view built as a left join of `collectionItems` onto the overrides. That every tab, search and filter reads it is the discovery agent's reading and was not re-read. The union in Option 2 would be a redesign of this view.
* That Shiny ids are always 32 hex characters: checked on one export file only, not a guarantee of the Shiny format. Option 1's own test of the prefix-scoped delete is the check that would catch a collision. A Shiny wipe of `pc:` rows also removes any custom-field value saved on them for later re-attachment (ADR-23), which follows from the stated loss but was not tested.
* The dedupe heuristic in Decision Drivers (matching on `pricecharting_id` plus grade) was not tried against the two files.
* `lib/annualized_return.dart:19-23`, that `dateAdded` drives the return ranking, is the discovery agent's reading.
* Pub.dev `csv` 8.0.0 handles quoted fields; the page does not say commas or newlines inside quotes. The code comment at `collection_list_screen.dart:38-39` claims they work; not run against this file.
* The drift views page shows only a join-based view and does not mention a union. The drift migrations page shows nullable column examples and states no rule on NOT NULL, defaults or unique constraints. Neither page was re-fetched by the tick.
* What `include-string` and `grading-company` hold for a raw or sealed PriceCharting row (none in the file; 206 of 354 Shiny rows are Ungraded), and the currency of each `cost-basis-in-pennies` value (the notes show S$ and JPY).
* Whether a re-import overwrites text typed into the `extra` box on the detail screen: not tested.
* Whether ADR-24's language lookup, keyed on Shiny alias names, finds PriceCharting rows: it should for rows linked by K (they take Shiny's set name) and not for rows that keep a printed set name. Inferred, not tested.
* The Shiny sample having no certificate id field, from the discovery agent's read of the first row only.
* Pyholofoil precedent (`13pyholofoil.wiki` Deferred.md line 11, REQ-003): a second source with no catalog-match id risks fragmenting free-text set and product names. Read by the discovery agent; corroborates the set-name driver, not a mechanism.
* Shiny (https://getshiny.io) and `reference/shiny/` were not checked. No new widget is designed here: the entry point is left to the REQ, and no mock was built.

## References

Evidence, from the discovery agent, with the tick's own corrections:

* `/Users/dennislwm/fx-git-pull/13pytcgbrowser/app/data/collection_20261120.csv` -- 140 data rows, 73 distinct `id`, 140 distinct `grading-cert-id` (jq, the tick).
* `/Users/dennislwm/fx-git-pull/13pyholofoil/input/ShinyExport-20261031.json` -- 354 rows; 53 of the 73 PriceCharting product ids equal some row's `pricecharting_id` (jq, the tick). The agent's count of 317 rows with a real `pricecharting_id` reproduces with `sqlite3` (the other 37 hold the text "null"); the tick's earlier jq check counted the text "null" as present and was wrong.
* `/Users/dennislwm/fx-git-pull/16holovault/lib/screens/collection_list_screen.dart:40-60, 73-100, 134-173, 222-245`, `lib/database/database.dart:85, 278-283, 403-407`, `lib/import_schema.dart:8-9, 21-32`, `lib/collection_search.dart:459-470` -- read by the tick.
* https://pub.dev/packages/csv -- csv 8.0.0 handles quoted fields.
* https://drift.simonbinder.eu/dart_api/views/ -- a join-based view; no union shown.
* https://drift.simonbinder.eu/migrations/ -- nullable `addColumn` examples.

Related: [ADR-10](adr-10-reimport-supersession.md) (the full-snapshot delete this record stresses), [ADR-11](adr-11-import-record-validation.md) (row validation), [ADR-17](adr-17-collection-composition-breakdown.md) (derived category), [ADR-24](adr-24-set-language-on-rows.md) (set-name lookup), [ADR-23](adr-23-export-import-custom-fields.md) (overrides re-attach on re-import of the same id).
