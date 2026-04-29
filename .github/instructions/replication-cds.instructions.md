---
description: 'Authoritative rules for generating CDC-replication CDS views (1:1 ZBV_I_ over a single SAP table) for the ABAP Pipeline Engine, SAP Data Intelligence Replication Flows, and SAP Datasphere. Covers VDM annotations, CDC delta mapping, and SE11 metadata requirements. For full-load-only extraction views, see data-extraction-cds.instructions.md.'
applyTo: '**/*.cds.ddl'
---

# Instruction: Replication-Ready CDS Views (CDC)

Use when: generating a CDS view that will replicate one SAP table to a
downstream system **with change data capture (CDC)** — incremental delta of
inserts, updates, and deletions. Typical consumers:

- ABAP Pipeline Engine (CDS-based extraction with CDC)
- SAP Data Intelligence Replication Flow (ABAP CDS connector)
- SAP Datasphere Replication Flow / remote table (SAP ABAP connector)

For **full-load only** extraction views (no CDC), use the sibling instruction
file [`data-extraction-cds.instructions.md`](./data-extraction-cds.instructions.md).
The two patterns share most structural rules; only the `@Analytics`
annotation block differs.

---

## Universal-Rule Overrides

These rules **override** parts of the universal CDS rules:

- Layer is always **`ZBV_I_<NAME>`** only — no `ZTF`/`ZCL`/`ZCV`/`ZOV` stack.
- Field aliases use **VDM CamelCase** semantic names, NOT the universal
  ALL-CAPS rule. The DB column references on the `select from` side stay
  in their natural lowercase form (no aliasing wrapper).
- `@AccessControl.authorizationCheck: #CHECK` — not `#NOT_REQUIRED`.
- The annotation block is a single nested `@Analytics: { … }` literal.

---

## 1. Pattern — One View, One Table, 1:1 with CDC

```abap
@AbapCatalog.sqlViewName: 'ZBVI<NAME>'                  -- ≤16, letters only
@EndUserText.label: '<concise label>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #CHECK
@VDM.viewType: #BASIC
@ObjectModel.representativeKey: ['<KeyAlias1>', '<KeyAlias2>', ...]
@Analytics: {
      dataCategory: #DIMENSION,                          -- or #FACT
      dataExtraction: {
        enabled: true,
        delta.changeDataCapture: {
          mapping:
            [
              {
                table: '<TABLE>',
                role: #MAIN,
                viewElement: ['<KeyAlias1>', '<KeyAlias2>', ...],
                tableElement: ['<KEY1>', '<KEY2>', ...]
              }
             ]
         }
      }
    }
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

### Structural Rules

- One CDS view per table. **Never** join.
- View name: `ZBV_I_<NAME>` (the `I_` denotes "Interface", VDM convention).
  `<NAME>` MUST be a **semantic business name** chosen by the user or derived
  from business context — **never** the technical table name. Examples:
  `ScheduleLines` (not `EKET`), `PurchaseOrders` (not `EKKO`),
  `CustomerMaster` (not `KNA1`). If the user does not provide a name, ask once.
- SQL view name: `ZBVI<NAME>`, ≤ 16 characters, letters only.
- All key columns appear FIRST with the `key` keyword, in table key order.
- Every selected field has a CamelCase semantic alias. Source-side column
  names stay lowercase (matching SE11 / DDIC casing).
- No `where`, no `with parameters`, no aggregation, no `union`.
- No `@Metadata.ignorePropagatedAnnotations` — replication views are
  sources, not consumers.

---

## 2. Annotations

| Annotation | Required | Purpose |
|---|---|---|
| `@AbapCatalog.sqlViewName` | yes | DB view name. ≤ 16 letters. |
| `@EndUserText.label` | yes | Short business label. |
| `@AbapCatalog.compiler.compareFilter` | yes | Standard VDM. |
| `@AccessControl.authorizationCheck: #CHECK` | yes | Replication views must enforce auth checks. |
| `@VDM.viewType: #BASIC` | yes | Basic interface view. |
| `@ObjectModel.representativeKey` | yes | CamelCase key aliases — drives Datasphere / DI key detection. |
| `@Analytics.dataCategory` | yes | `#DIMENSION` (master-data-like) or `#FACT` (transactional). |
| `@Analytics.dataExtraction.enabled` | yes | Flags the view to the extraction framework. |
| `@Analytics.dataExtraction.delta.changeDataCapture.mapping` | yes | Wires view keys to source-table keys for the CDC framework. |

### Mapping Element Types

- `table` — source SAP table name (uppercase string literal).
- `role` — `#MAIN` for the table this view replicates. Additional `#REFERENCE`
  entries are allowed when keys are inherited from related tables (rare for
  1:1 views — leave to architect review).
- `viewElement` — array of CamelCase aliases that form the view-side key.
- `tableElement` — array of DB column names that form the table-side key.
  Length and order MUST match `viewElement`.

---

## 3. Field Aliases — VDM CamelCase

Aliases are the public contract. Use the standard SAP VDM names where they
exist, otherwise construct a self-describing CamelCase name.

| Pattern | Example |
|---|---|
| Identifier | `MATNR → MaterialNumber`, `KUNNR → Customer` |
| Org unit | `WERKS → Plant`, `BUKRS → CompanyCode`, `KOKRS → ControllingArea` |
| Dates | `KADAT → CostingDateFrom`, `BIDAT → CostingDateTo` |
| Indicator / flag | `KKZMA → ManualFlag`, `KZWRT → IsValuated` |
| Free type | `BWTAR → ValuationType`, `BWKEY → ValuationArea` |

If an alias is the agent's invention (not a known SAP VDM name), flag it
for the user to confirm.

---

## 4. SE11 Metadata is Mandatory — Always Ask

The agent **must never invent, guess, or assume** field names, key order, or
types for any table — including well-known standard SAP tables. Real
activations fail when guessed fields do not exist in the specific release or
configuration.

**Rule: always ask the user to paste their SE11 field list before generating
any DDL.** The request must be a single short message:

> *Please paste the field list from SE11 → Table `<TABLE>` → Display
> (all fields with their technical names). I'll generate the view from that.*

Acceptable inputs (any one is sufficient):

1. SE11 copy/paste or screenshot of the field list.
2. The table's DDIC DDL source (e.g., a `.tabl` or transport export).
3. An existing CDS view on the same table the agent can mine.

Do **not** generate any DDL until at least one of the above is in hand.
There is no "known-table fast path" — every table requires confirmed metadata.

---

## 5. Field Hygiene

- **Preserve all keys.** Dropping a key triggers
  `REPLICATION_LOSSY_PROJECTION` (medium).
- **Client field**: replication views over client-dependent tables inherit
  `MANDT` / `RCLNT` / `CLIENT` automatically — do NOT include the client
  column in the alias list. The replication framework handles it.
- **Audit fields** (`ERDAT`, `ERZET`, `AEDAT`, `AETIM`, `LAEDA`, `LASTC`,
  `LAST_CHG_DATE_TIME`): keep them when present — useful for downstream
  auditing even when CDC is the delta source.
- **Cluster / pool fields**: do not expose. Replication will fail.
- **No `cast()`**. Stable types only.
- **No `union`**. One table per view.

---

## 6. CDC Not Available?

If the user knows or the agent determines that the table is not enrolled in
the S/4HANA CDS-based extraction framework, **switch to the full-load
pattern** in [`data-extraction-cds.instructions.md`](./data-extraction-cds.instructions.md)
and tell the user explicitly which pattern was chosen and why.

For tables that have a `last-changed`-style date / timestamp field but no
CDC enrollment, the date-field delta variant
(`@Analytics.dataExtraction.delta.byElement`) can be used as a middle ground.
Prefer asking the user before applying it.

---

## 7. Validation (in addition to the universal § 2.9 checks)

| Rule | Check |
|---|---|
| `replicationSingleTable` | View has exactly one source, no joins, no parameters. |
| `replicationVdmType` | `@VDM.viewType: #BASIC` present. |
| `replicationAuthCheck` | `@AccessControl.authorizationCheck: #CHECK`. |
| `replicationDataCategory` | `@Analytics.dataCategory` is `#DIMENSION` or `#FACT`. |
| `replicationExtractionEnabled` | `@Analytics.dataExtraction.enabled: true`. |
| `replicationCdcMapping` | `mapping` lists `viewElement`/`tableElement` with equal length and matching key order. |
| `replicationRepresentativeKey` | `@ObjectModel.representativeKey` matches the `key` aliases in the SELECT list (same order, same names). |
| `replicationKeysComplete` | Every key field of the table is in the SELECT list with `key`. |
| `replicationCamelCaseAliases` | Every selected field has a CamelCase alias. No bare lowercase names in the public surface. |
| `replicationNoAggregation` | No `sum/min/max/avg/count`, no `group by`. |
| `replicationNoParameters` | No `with parameters`. |
| `replicationSqlViewLetters` | SQL view name is `[A-Z]{1,16}`. |

---

## 8. Documentation

Do **not** generate a `_Replication_Contract.md` unless the user explicitly
requests documentation. Replication views are simple and self-describing;
unsolicited contract documents add noise.

If documentation is requested, include: source table + metadata source,
delta strategy, key mapping table (alias → DB column), field list with type,
length, and semantic, plus any warnings emitted with severity.

---

## 9. Reference Example

For `KEKO` (Product Costing Header):

```abap
@AbapCatalog.sqlViewName: 'ZBVIPRODCOSTHDR'
@EndUserText.label: 'Extract Product Costing Header'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #CHECK
@VDM.viewType: #BASIC
@ObjectModel.representativeKey: ['ReferenceObject', 'CostEstimateNumber',
                                 'CostingType', 'CostingDate',
                                 'CostingVersion', 'ValuationVariant',
                                 'ManualFlag']
@Analytics: {
      dataCategory: #DIMENSION,
      dataExtraction: {
        enabled: true,
        delta.changeDataCapture: {
          mapping:
            [
              {
                table: 'KEKO',
                role: #MAIN,
                viewElement: ['ReferenceObject', 'CostEstimateNumber',
                              'CostingType', 'CostingDate', 'CostingVersion',
                              'ValuationVariant', 'ManualFlag'],
                tableElement: ['BZOBJ', 'KALNR', 'KALKA', 'KADKY', 'TVERS',
                               'BWVAR', 'KKZMA']
              }
             ]
         }
      }
    }
define view ZBV_I_PRODCOSTHDR
  as select from keko
{
  key bzobj as ReferenceObject,
  key kalnr as CostEstimateNumber,
  key kalka as CostingType,
  key kadky as CostingDate,
  key tvers as CostingVersion,
  key bwvar as ValuationVariant,
  key kkzma as ManualFlag,
      matnr as MaterialNumber,
      werks as Plant,
      ...
}
```
