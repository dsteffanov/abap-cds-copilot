---
description: 'Authoritative rules for generating full-load data-extraction CDS views (1:1 ZBV_I_ over a single SAP table) for SAP Data Intelligence and SAP Datasphere when CDC is not used. No delta annotations. For CDC-replication, see replication-cds.instructions.md.'
applyTo: '**/*.cds.ddl'
---

# Instruction: Full-Load Data-Extraction CDS Views

Use when: generating a CDS view that will be read by **SAP Data Intelligence**
or **SAP Datasphere** (typically loaded into a data lake) using a **periodic
full-load** strategy — no incremental delta, no CDC framework involvement.

This is **not replication**. Replication implies an ongoing delta stream
(inserts, updates, deletions) tracked by SAP's CDC framework. Full-load
extraction is a simpler contract: the consumer reads the entire view on a
schedule.

For **CDC-based replication views**, use the sibling instruction file
[`replication-cds.instructions.md`](./replication-cds.instructions.md).
The two patterns share most structural rules; only the `@Analytics`
annotation block differs.

---

## When to Choose Full-Load over CDC

| Choose full-load when… | Choose CDC when… |
|---|---|
| Custom Z-tables (rarely CDC-enrolled) | Standard SAP tables enrolled in the S/4HANA extraction framework |
| Volumes are small enough for periodic reload | Volumes large; only deltas are economical |
| The downstream system manages its own change tracking | Downstream wants real-time / near-real-time deltas |
| The user explicitly says "data extraction view", "full load", "Datasphere initial load" | The user explicitly says "replication", "CDC", "delta", "incremental" |
| CDC is unavailable for the table in this release | CDC is available and stable for the table |

If the user does not specify, ask **one** question:

> *Should the extraction be delta-capable (CDC) or full-load only?*

---

## Universal-Rule Overrides

These are the same overrides as for CDC replication:

- Layer is always **`ZBV_I_<NAME>`** only — no `ZTF`/`ZCL`/`ZCV`/`ZOV` stack.
- Field aliases use **VDM CamelCase**, NOT ALL CAPS. Source-side column
  references stay lowercase.
- `@AccessControl.authorizationCheck: #CHECK` — not `#NOT_REQUIRED`.

---

## 1. Pattern — Full-Load 1:1 Extraction

```abap
@AbapCatalog.sqlViewName: 'ZBVI<NAME>'                  -- ≤16, letters only
@EndUserText.label: '<concise label>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #CHECK
@VDM.viewType: #BASIC
@Analytics: { dataCategory: #DIMENSION,
              dataExtraction.enabled: true }
define view ZBV_I_<NAME>
  as select from <table>
{
  key <key_col_1> as <KeyAlias1>,
  key <key_col_2> as <KeyAlias2>,
  ...
      <col>       as <SemanticAlias>,
      ...
}
```

### Differences vs. CDC Replication Pattern

- No `delta.changeDataCapture.mapping` block.
- No `@ObjectModel.representativeKey` (not required for full-load).
- `@Analytics` uses the compact inline form: `{ dataCategory: …,
  dataExtraction.enabled: true }`.

### Structural Rules (same as CDC pattern)

- One CDS view per table. **Never** join.
- View name: `ZBV_I_<NAME>` where `<NAME>` is a **semantic business name**,
  never the technical table name. Examples: `ScheduleLines` (not `EKET`),
  `PurchaseOrders` (not `EKKO`). Ask once if not provided.
- SQL view name: `ZBVI<NAME>`, ≤ 16 characters, letters only.
- All key columns appear FIRST with the `key` keyword, in table key order.
- Every selected field has a CamelCase semantic alias.
- No `where`, no `with parameters`, no aggregation, no `union`.

---

## 2. Annotations

| Annotation | Required | Purpose |
|---|---|---|
| `@AbapCatalog.sqlViewName` | yes | DB view name. ≤ 16 letters. |
| `@EndUserText.label` | yes | Short business label. |
| `@AbapCatalog.compiler.compareFilter` | yes | Standard VDM. |
| `@AccessControl.authorizationCheck: #CHECK` | yes | Auth checks must apply. |
| `@VDM.viewType: #BASIC` | yes | Basic interface view. |
| `@Analytics.dataCategory` | yes | `#DIMENSION` (master-data-like) or `#FACT` (transactional). |
| `@Analytics.dataExtraction.enabled` | yes | Flags the view to the extraction framework. |

Notably **absent** from this pattern:

- `@ObjectModel.representativeKey` — only relevant for CDC.
- `@Analytics.dataExtraction.delta.changeDataCapture.mapping` — only for CDC.

---

## 3. Field Aliases — VDM CamelCase

Same conventions as the CDC pattern (see § 3 of
[`replication-cds.instructions.md`](./replication-cds.instructions.md#3-field-aliases-vdm-camelcase)):
prefer canonical SAP VDM names where they exist (`MATNR → MaterialNumber`,
`KUNNR → Customer`, `WERKS → Plant`), otherwise propose a self-describing
CamelCase name and flag it for the user to confirm.

---

## 4. SE11 Metadata is Mandatory — Always Ask

Same rule as CDC: never invent, guess, or assume field names, key order, or
types. Always request the SE11 field list before generating any DDL.

> *Please paste the field list from SE11 → Table `<TABLE>` → Display
> (all fields with their technical names). I'll generate the view from that.*

Acceptable inputs: SE11 copy/paste / screenshot, DDIC / `.tabl` export, or an
existing CDS view on the same table.

There is no "known-table fast path" — every table requires confirmed metadata.

---

## 5. Field Hygiene

Same as CDC pattern:

- **Preserve all keys.** Dropping a key triggers
  `REPLICATION_LOSSY_PROJECTION` (medium).
- **Client field** is inherited automatically — do NOT expose `MANDT` /
  `RCLNT` / `CLIENT` in the alias list.
- **Audit fields** (`ERDAT`, `ERZET`, `AEDAT`, `AETIM`, `LAEDA`,
  `LAST_CHG_DATE_TIME`): keep them when present.
- **Cluster / pool fields**: do not expose.
- **No `cast()`**. Stable types only.
- **No `union`**. One table per view.

---

## 6. Validation (in addition to the universal § 2.9 checks)

| Rule | Check |
|---|---|
| `extractionSingleTable` | View has exactly one source, no joins, no parameters. |
| `extractionVdmType` | `@VDM.viewType: #BASIC` present. |
| `extractionAuthCheck` | `@AccessControl.authorizationCheck: #CHECK`. |
| `extractionDataCategory` | `@Analytics.dataCategory` is `#DIMENSION` or `#FACT`. |
| `extractionEnabled` | `@Analytics.dataExtraction.enabled: true`. |
| `extractionNoCdcAnnotations` | No `delta.changeDataCapture.mapping` and no `@ObjectModel.representativeKey` (those belong to the CDC pattern). |
| `extractionKeysComplete` | Every key field of the table is in the SELECT list with `key`. |
| `extractionCamelCaseAliases` | Every selected field has a CamelCase alias. |
| `extractionNoAggregation` | No `sum/min/max/avg/count`, no `group by`. |
| `extractionNoParameters` | No `with parameters`. |
| `extractionSqlViewLetters` | SQL view name is `[A-Z]{1,16}`. |

---

## 7. Documentation

Do **not** generate a contract document unless the user explicitly requests
documentation. If requested, emit `<NAME>_Extraction_Contract.md` with:

- Source table + metadata source (user-provided SE11, with date)
- Field list with type, length, semantic
- Key fields
- Notes that the view is **full-load only** — no delta capability
- Any warnings emitted with severity

---

## 8. Reference Example

Generic full-load extraction view over a custom Z-table `ZCO_PRODUCT`:

```abap
@AbapCatalog.sqlViewName: 'ZBVIPRODUCTEXT'
@EndUserText.label: 'Extract Product Master (Custom)'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #CHECK
@VDM.viewType: #BASIC
@Analytics: { dataCategory: #DIMENSION,
              dataExtraction.enabled: true }
define view ZBV_I_ProductExt
  as select from zco_product
{
  key product_id   as ProductID,
  key plant        as Plant,
      product_name as ProductName,
      uom          as UnitOfMeasure,
      created_on   as CreatedOn,
      created_by   as CreatedBy,
      changed_on   as LastChangedOn,
      changed_by   as LastChangedBy
}
```
