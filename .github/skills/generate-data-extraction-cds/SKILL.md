---
name: generate-data-extraction-cds
description: 'Generate full-load data-extraction CDS views (1:1 ZBV_I_ over a single SAP table) for SAP Data Intelligence and SAP Datasphere when CDC is not used. No delta annotations. Always asks for the SE11 field list before generating. Use when the user mentions full-load extraction, periodic load, or asks for a Datasphere/DI source view without CDC. For CDC replication, use generate-replication-cds.'
---

# Skill: generate-data-extraction-cds

Produce a single 1:1 base view (`ZBV_I_<NAME>`) over one SAP table that is
consumable as a **full-load data-extraction source** by:

- SAP Data Intelligence (ABAP CDS connector / pipeline)
- SAP Datasphere (full-load remote table or scheduled extraction)

This is **not replication**. The view emits no CDC annotations and no delta
configuration — the consumer is expected to read the entire view on a
schedule. For CDC-based replication, use the sibling skill
[`generate-replication-cds`](../generate-replication-cds/SKILL.md).

This skill does **not** compose with `author-cds-view` or
`translate-calculation-view` — extraction views are flat, single-table
projections.

---

## Prerequisites

1. `.github/copilot-instructions.md` — § 2 Universal Core (note that § 10
   replication overrides apply)
2. `.github/instructions/data-extraction-cds.instructions.md` — **authoritative**
3. `.github/instructions/cds-views.instructions.md` — base DDL syntax
4. `.github/skills/generate-cds-view/SKILL.md` — file emission

---

## Inputs

- **Table name** (e.g., `ZCO_PRODUCT`, `MARA`).
- **SE11 field list** — copy/paste from SE11 or one of the alternatives in § 4
  of `data-extraction-cds.instructions.md`. **Always required**; ask if missing.
- **Semantic business name** for the view (e.g., `ProductExt`,
  `MaterialMaster`). Becomes `ZBV_I_<NAME>`. Ask once if missing.

Optional:

- **Target system(s)**: SAP DI / Datasphere.
- **dataCategory**: `#DIMENSION` or `#FACT`.

---

## Pipeline

### Phase 1 — Confirm Mode

If the user has not made it clear they want **full-load** (vs. CDC
replication), ask once:

> *Should the extraction be delta-capable (CDC/incremental) or full-load only?*

If the user picks CDC, hand off to
[`generate-replication-cds`](../generate-replication-cds/SKILL.md).

### Phase 2 — Collect SE11 Metadata

If the SE11 field list was not pasted in the request, send exactly this short
reply and wait:

> *Please paste the field list from SE11 → Table `<TABLE>` → Display
> (field names + types are enough). I'll generate the view from that.*
>
> *And: what business name should I use for the view? I'll name it
> `ZBV_I_<YourName>` (e.g., `ZBV_I_ProductExt`).*

Do not generate any DDL until both pieces are in hand.

### Phase 3 — Build the Field Map

Using **only** the user-provided SE11 fields, construct:

| DB column | Type | Key? | CamelCase alias | Source of alias |
|---|---|---|---|---|

Aliases come from (priority order):

1. SAP VDM canonical name (e.g., `MATNR → MaterialNumber`).
2. Domain glossary the agent is aware of.
3. Self-describing CamelCase derived from the column's SE11 short text.

If any alias is the agent's invention (priority 3), flag it for the user to
confirm before generating.

### Phase 4 — Emit the View

Single file: `tmp/<NAME>/ZBV_I_<NAME>.cds.ddl`.

Annotation block (per § 1 of `data-extraction-cds.instructions.md`):

```abap
@AbapCatalog.sqlViewName: 'ZBVI<NAME>'
@EndUserText.label: '<label>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #CHECK
@VDM.viewType: #BASIC
@Analytics: { dataCategory: #DIMENSION,
              dataExtraction.enabled: true }
```

**Notably absent**: no `@ObjectModel.representativeKey`, no
`delta.changeDataCapture.mapping`. Including either pushes the view into the
CDC pattern, which is a different contract.

Field list:
- All key fields first, marked `key`, in table key order.
- All non-key replicable fields after.
- Every field gets a CamelCase alias.
- Source-side column references stay lowercase.

### Phase 5 — Validate

Run universal § 2.9 checks **plus** § 6 of
`data-extraction-cds.instructions.md`:

- `extractionSingleTable`
- `extractionVdmType`
- `extractionAuthCheck`
- `extractionDataCategory`
- `extractionEnabled`
- `extractionNoCdcAnnotations`
- `extractionKeysComplete`
- `extractionCamelCaseAliases`
- `extractionNoAggregation`
- `extractionNoParameters`
- `extractionSqlViewLetters`

### Phase 6 — Documentation (only if requested)

Do **not** emit `_Extraction_Contract.md` unless the user explicitly asks.

---

## Output Layout

```
tmp/<NAME>/
  ZBV_I_<NAME>.cds.ddl
  <NAME>_Extraction_Contract.md   ← only if documentation explicitly requested
```

---

## Hard Constraints

- **One table per view.** No joins, no `union`, no `with parameters`,
  no aggregation, no `where`.
- **Never invent fields or types.** Project only fields the user provided.
- **Never use the technical table name as the view name.** `ZBV_I_ZCO_PRODUCT`
  is wrong; `ZBV_I_ProductExt` is right.
- **No CDC annotations.** Including `@ObjectModel.representativeKey` or
  `delta.changeDataCapture.mapping` makes this a replication view, not a
  full-load view.
- **VDM CamelCase aliases only.**
- **`@AccessControl.authorizationCheck: #CHECK`** — never `#NOT_REQUIRED`.
- **No unsolicited documentation.**

---

## Reply Format

After generation:

- One-sentence summary: table, view name, "full-load only".
- Link to the generated `.cds.ddl` file.
- Severity-grouped warnings, if any.

If the agent stopped at Phase 1 / 2 awaiting input, the reply is just the
short question — no DDL, no documentation.
