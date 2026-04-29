---
name: generate-replication-cds
description: 'Generate CDC-replication CDS views (1:1 ZBV_I_ over a single SAP table) for the ABAP Pipeline Engine, SAP Data Intelligence Replication Flows, and SAP Datasphere. Always asks for the SE11 field list before generating. Use when the user mentions replication, CDC, Replication Flow, or incremental delta. For full-load-only extraction, use generate-data-extraction-cds.'
---

# Skill: generate-replication-cds

Produce a single 1:1 base view (`ZBV_I_<NAME>`) over one SAP table that is
consumable as a **CDC replication source** by:

- ABAP Pipeline Engine (CDS-based extraction with CDC)
- SAP Data Intelligence Replication Flow (ABAP CDS connector)
- SAP Datasphere Replication Flow / remote table

For **full-load only** extraction (no CDC), use the sibling skill
[`generate-data-extraction-cds`](../generate-data-extraction-cds/SKILL.md).

This skill does **not** compose with `author-cds-view` or
`translate-calculation-view` — replication views are flat, single-table
projections. If a multi-table replication is requested, refuse and direct
the user to model joins downstream (in the target system or via a separate
analytical view).

---

## Prerequisites

1. `.github/copilot-instructions.md` — § 2 Universal Core (note that § 10
   replication overrides apply)
2. `.github/instructions/replication-cds.instructions.md` — **authoritative**
3. `.github/instructions/cds-views.instructions.md` — base DDL syntax
4. `.github/skills/generate-cds-view/SKILL.md` — file emission

---

## Inputs

- **Table name** (e.g., `KEKO`, `MARA`).
- **SE11 field list** — copy/paste from SE11 or one of the alternatives in § 4
  of `replication-cds.instructions.md`. **Always required**; ask if missing.
- **Semantic business name** for the view (e.g., `ProdCostHeader`,
  `MaterialMaster`). Becomes `ZBV_I_<NAME>`. Ask once if missing.

Optional:

- **Target system(s)**: Pipeline Engine / DI Replication Flow / Datasphere.
- **dataCategory**: `#DIMENSION` or `#FACT`.
- A subset of fields to include (default: all fields in the SE11 list).

---

## Pipeline

### Phase 1 — Confirm Mode

If the user has not made it clear they want **CDC replication** (vs. full-load
extraction), ask once:

> *Should the extraction be delta-capable (CDC/incremental) or full-load only?*

If the user picks full-load, hand off to the
[`generate-data-extraction-cds`](../generate-data-extraction-cds/SKILL.md)
skill instead.

### Phase 2 — Collect SE11 Metadata

If the SE11 field list was not pasted in the request, send exactly this short
reply and wait:

> *Please paste the field list from SE11 → Table `<TABLE>` → Display
> (field names + types are enough). I'll generate the view from that.*
>
> *And: what business name should I use for the view? I'll name it
> `ZBV_I_<YourName>` (e.g., `ZBV_I_ProdCostHeader`).*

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

Annotation block (per § 1 of `replication-cds.instructions.md`):

```abap
@AbapCatalog.sqlViewName: 'ZBVI<NAME>'
@EndUserText.label: '<label>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #CHECK
@VDM.viewType: #BASIC
@ObjectModel.representativeKey: [<KeyAliases>]
@Analytics: {
      dataCategory: #DIMENSION,
      dataExtraction: {
        enabled: true,
        delta.changeDataCapture: {
          mapping:
            [{ table: '<TABLE>', role: #MAIN,
               viewElement: [<KeyAliases>], tableElement: [<KEY_COLS>] }]
        }
      }
    }
```

Field list:
- All key fields first, marked `key`, in table key order.
- All non-key replicable fields after.
- Every field gets a CamelCase alias.
- Source-side column references stay lowercase.

### Phase 5 — Validate

Run universal § 2.9 checks **plus** § 7 of `replication-cds.instructions.md`:

- `replicationSingleTable`
- `replicationVdmType`
- `replicationAuthCheck`
- `replicationDataCategory`
- `replicationExtractionEnabled`
- `replicationCdcMapping` (matching length and order)
- `replicationRepresentativeKey` (matches `key` aliases)
- `replicationKeysComplete`
- `replicationCamelCaseAliases`
- `replicationNoAggregation`
- `replicationNoParameters`
- `replicationSqlViewLetters`

### Phase 6 — Documentation (only if requested)

Do **not** emit `_Replication_Contract.md` unless the user explicitly asks.

---

## Output Layout

```
tmp/<NAME>/
  ZBV_I_<NAME>.cds.ddl
  <NAME>_Replication_Contract.md   ← only if documentation explicitly requested
```

---

## Hard Constraints

- **One table per view.** No joins, no `union`, no `with parameters`,
  no aggregation, no `where`.
- **Never invent fields or types.** Project only fields the user provided.
- **Never use the technical table name as the view name.** `ZBV_I_KEKO` is
  wrong; `ZBV_I_ProdCostHeader` is right.
- **Never alias on the source side.** `as select from keko` (lowercase),
  not `as select from KEKO as A`.
- **VDM CamelCase aliases only.** Universal ALL-CAPS does NOT apply.
- **`@AccessControl.authorizationCheck: #CHECK`** — never `#NOT_REQUIRED`.
- **No unsolicited documentation.**

---

## Reply Format

After generation:

- One-sentence summary: table, view name, CDC enabled.
- Link to the generated `.cds.ddl` file.
- Severity-grouped warnings, if any.

If the agent stopped at Phase 1 / 2 awaiting input, the reply is just the
short question — no DDL, no documentation.
