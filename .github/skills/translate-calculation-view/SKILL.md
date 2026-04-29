---
name: translate-calculation-view
description: 'Translate SAP HANA .hdbcalculationview XML into ABAP CDS DDL view stack for S/4HANA. Designs table functions, base views, composite views, and consumption views with migration plan and documentation. Use when translating or migrating HANA calculation views.'
---

# Skill: translate-calculation-view

Translate a `.hdbcalculationview` XML file into one or more ABAP CDS DDL files
for S/4HANA, plus a migration plan and documentation.

---

## Prerequisites

Before any translation, read these instruction files (in this order):
1. `.github/instructions/hdbcalculationview.instructions.md` — parsing rules
2. `.github/instructions/cds-views.instructions.md` — CDS syntax reference
3. `.github/instructions/table-functions.instructions.md` — table function DDL, AMDP, computed columns
4. `.github/instructions/hdbfunction.instructions.md` — if functions are involved

## Additional Input: `.hdbsynonym` Files

The user may provide `.hdbsynonym` files alongside calculation views. These are
JSON files that map synonym names to their target table and schema:

```json
"ACDOCA_X40": { "target": { "object": "ACDOCA", "schema": "SAPX40_R" } },
"LFB1":      { "target": { "object": "LFB1",   "schema": "SAPX40_R" } }
```

When available, use the synonym file to:
- **Resolve schemas for suffix-less synonyms** (e.g., `LFB1` → `SAPX40_R`).
  If the schema follows `SAP<SFX>_R`, reverse-derive the suffix (`SAPX40_R` →
  `_X40`) and use it in artifact names: `ZTF_LFB1_X40`, `ZBV_LFB1_X40`.
- **Confirm schema for suffixed synonyms** (e.g., verify `ACDOCA_X40` really
  maps to `SAPX40_R`).
- **Detect non-standard schemas** (e.g., `MIGADP`, `BW4_XSA`) that don’t follow
  the `SAP<SFX>_R` pattern. Emit `SCHEMA_NON_STANDARD` warning for these.
- **Extract the real table name** from the `"object"` field, which may differ
  from the synonym name (e.g., `HRRP_X40` → object `HRRP_NODE`).

---

## Pipeline

### Phase 1: Parse the Calculation View

Follow the parsing steps in `hdbcalculationview.instructions.md`:

1. Extract metadata (viewId, dataCategory, description).
2. Extract data sources with source-name resolution.
3. Extract local variables and input parameters → map to CDS parameters.
4. Extract calculation nodes in dependency order.
5. Extract logical model (output attributes, measures, calculated attributes).
6. Classify every formula using the function mapping table in
   `cds-views.instructions.md` § 6.
7. Build topological order of nodes.

### Phase 2: Design the CDS View Stack

Map each relevant node to a CDS view following these rules:

#### Rule 1: Table Function Per Raw Table ONLY

**Every raw table (synonym)** referenced in a calculation view MUST have a CDS
table function (`ZTF_`) and AMDP class (`ZCL_`) for cross-schema access.

- Table function name: `ZTF_<SYNONYM>` (ALL CAPS, including suffix)
- AMDP class: `ZCL_<SYNONYM>`
- AMDP method: `ZMETH_<SYNONYM>`
- Schema: derived from suffix (`_X40` → `SAPX40_R`)
- **Client field** (`MANDT`, `RCLNT`, or `CLIENT`): ALWAYS the first field in `returns {}`,
  typed as `s_mandt`. Use the same name as the source table. See
  `.github/instructions/table-functions.instructions.md` § 2 for the known
  client field exceptions list (e.g., BUT000 uses `CLIENT`, not `MANDT`).
- **ALL key fields** of the table MUST be included in the TF/AMDP/BV even if
  the calculation view only uses a subset. The TF/AMDP/BV is a reusable
  project-wide artifact.
- **Column naming fidelity**: Field names in TF/AMDP MUST be the exact database
  column names. If a calculation view renames a column via `<mapping target="Y"
  source="X">`, use `X` (the real column) in TF/AMDP. The alias `Y` belongs
  in CDS composite/consumption views only.
- **Identifier safety**: If a real DB column name is not a valid ABAP CDS
  identifier (for example `/1MD/0GACCOUNT` or a name starting with `_`), select
  the real column in AMDP and alias it to a CDS-safe field that starts with a
  letter (for example `F1MD_0GACCOUNT`). Use that alias consistently in ZTF,
  ZBV, and consuming ZCV/ZOV views.
- **Column lengths**: Must match the actual database column definition, not
  lengths inferred from calculation view display attributes.
- The SELECT in the AMDP method lists the same fields used in the calculation view
- **Computed columns** classified as `emit_in_amdp` (DAYNAME, DAYOFYEAR, LAST_DAY,
  etc.) are computed directly in the AMDP SQLScript and returned as additional
  columns. See `.github/instructions/table-functions.instructions.md`.
- If computed columns depend on input parameters, add `with parameters` to the
  CDS table function definition.

**CRITICAL CONSTRAINTS:**
- Table functions/AMDP classes are EXCLUSIVELY for raw database tables.
- Each AMDP method body is a single `RETURN SELECT … FROM <schema>.<table>`.
  **No joins, no sub-selects, no temporary tables, no variable assignments.**
- **NEVER** create a `ZTF_`/`ZCL_` for a data source that is another calculation
  view. Reference the already-migrated CDS entity in a composite/consumption view.

**SHARED ARTIFACT REUSE (critical for multi-view batches):**
- Before generating a new TF/AMDP/BV for any table, CHECK the shared artifact
  registry and the `tmp/` output directory for existing artifacts.
- If `ZTF_<SYNONYM>` / `ZCL_<SYNONYM>` / `ZBV_<SYNONYM>` already exist from a
  previously processed calculation view, **DO NOT create duplicates**.
- Reference the existing `ZBV_<SYNONYM>` directly in the new composite or
  consumption view.
- If the new consumer requires fields not yet in the existing TF/AMDP/BV,
  UPDATE the existing files to add the fields (append to the field list;
  never remove or rename existing fields).
- Record the new consumer in the shared artifact registry.

#### Rule 2: Base View Per Raw Table

**Every raw table** also gets a base view (`ZBV_`) that selects from the table
function. Base views are strictly 1:1 projections on a SINGLE table function.

| HANA Data Source Type       | CDS View Layer   | Naming Convention        |
|-----------------------------|------------------|--------------------------|
| Raw table (synonym)         | Base view        | `ZBV_<SYNONYM>`          |
| Another calculation view    | **NO** `ZBV_` — reference the migrated CDS entity directly in `ZCV_`/`ZOV_` |
| Join of 2+ nodes            | Composite view   | `ZCV_<MEANINGFULNAME>`   |
| Final output / aggregation  | Consumption view | `ZOV_<MEANINGFULNAME>`   |

- `<SYNONYM>` = original synonym name in ALL CAPS, including suffix (e.g., `<TABLE>_<SFX>`).
- Composite and consumption views use meaningful, descriptive names in ALL CAPS.
- ALL CAPS entity names. Entity name ≤ 30 chars.
- SQL view names: **uppercase, letters only** (no digits, underscores, or symbols), ≤ 16 chars.
- The **final output** of any multi-table calculation view is ALWAYS `ZCV_` or
  `ZOV_`, **never** `ZBV_`.

**SHARED ARTIFACT REUSE:** When a raw table’s `ZBV_` already exists from a
previously processed calculation view, reference it directly — do not create a
new `ZBV_`. The base view is a shared project-wide artifact, not per-calc-view.

#### Rule 3: Not Every Projection Node Needs Its Own View

- If a Projection node only selects columns (no filter, no calculation), it can
  be absorbed into the consuming Join view as a direct `select from ZBV_<SYNONYM>`.
- If a Join node is trivially a lookup (1 attribute, no filter), consider using
  a CDS association instead.
- Use judgment: favor fewer views when the logic is simple; favor separate views
  when filters/calculations are complex.
- **IMPORTANT:** When deciding whether to absorb a projection into a join view,
  always trace back to the raw table. The join itself MUST happen in a `ZCV_`
  or `ZOV_` view, never in an AMDP.

#### Rule 4: Logical Model Calculated Attributes

- `emit_cds_expr`: add to the consumption view's SELECT list as computed fields.
- `emit_in_amdp`: compute in the AMDP SQLScript layer. The AMDP method uses
  native HANA functions (DAYNAME, DAYOFYEAR, LAST_DAY, etc.) to pre-compute
  these columns. The CDS base view then simply selects them.
  Emit `EMIT_IN_AMDP` warning (medium severity).
- `emit_hierarchy`: the HANA source is an `inlineHierarchy` definition or a
  procedural tree-traversal function (WHILE loops over PARENTID/CHILDID/NEXTID).
  Migrate to a `define hierarchy` CDS view on S/4HANA 2020+. See
  `cds-views.instructions.md` § 5.9 for the full pattern. The stack is:
  `ZTF` → `ZBV` (with `_parent` self-assoc) → `ZH` → `ZBV` (filter) → `ZOV`.
- `emit_decimal_shift`: the formula is `DECIMAL_SHIFT(amount, currency)`. Use
  the **two-layer aggregation pattern**: `ZCV_` does GROUP BY + sum on raw
  (unshifted) amounts; `ZOV_` applies `decimal_shift()` and `currency_conversion()`
  to the pre-aggregated values. See `cds-views.instructions.md` §5.4.1.
- `emit_with_review`: translate to CDS with a `-- TODO: verify` comment.
- `requires_review`: exclude from CDS views entirely. Document in the
  **Architect Review** section and add a `-- TODO: requires architect review`
  comment.

**Calculated Column Placement Principle (CRITICAL):**
Keep the TF/AMDP layer as clean as possible. Only place calculations in AMDP
when the function is genuinely NOT available in CDS. Specifically:
- `CASE`, `LEFT`, `RIGHT`, `COALESCE`/`IFNULL`, `LOCATE`→`instr`, `CONCAT`,
  `SUBSTRING`, `LENGTH`, `REPLACE`, `ABS`, `ROUND`, etc. are ALL available
  in CDS and MUST be expressed in the CDS base view or composite view.
- **CASE WHEN restriction:** See `cds-views.instructions.md` § 5.6. Use
  `LIKE` for containment checks; use AMDP for positional checks.
  For equality checks involving string functions (for example
  `func(field, ...) = value`), rewrite to a **simple CASE** that places the
  function call on the `case` expression and values on `when` branches:
  `case func(field, ...) when value1 then ... when value2 then ... else ... end`.
  This works for any function (`right`, `left`, `substring`, `replace`, etc.)
  as long as all branches are equality comparisons.
- Only functions with NO CDS equivalent go into AMDP. Check the mapping
  table in `cds-views.instructions.md` § 6.

#### Rule 5: Measures and Aggregation

- If `dataCategory = 'CUBE'`, add `@Analytics.dataCategory: #CUBE` and use
  the two-layer pattern (see `cds-views.instructions.md` §5.4.1 and §7 Analytical Annotations).
- Measures with `aggregationType="sum"` → `@DefaultAggregation: #SUM` on the field.
- ALL non-aggregated fields MUST appear in `GROUP BY`.
- Add `@Semantics.amount.currencyCode` annotations for currency amount fields.

#### Rule 5b: Dedup Aggregation Nodes (CRITICAL)

See `hdbcalculationview.instructions.md` §4d for the full detection checklist.

**Summary:** Any `Calculation:AggregationView` node with no measures (only
attributes) is a **dedup node** — it performs implicit `SELECT DISTINCT`.
The corresponding CDS view MUST include `GROUP BY` on all SELECT fields.
Without this, downstream joins fan out and produce incorrect row counts.

Also: if `outputViewType="Aggregation"` with `dataCategory="DIMENSION"` on
the scenario element, the final `ZOV_` view MUST include `GROUP BY` on all
fields to mirror the dedup behavior.

#### Rule 5a: Projection Fidelity — Source Column vs. Logical Alias (CRITICAL)

Apply the **Projection Fidelity Rule** from `hdbcalculationview.instructions.md`
§4c at every CDS layer: TF/AMDP uses the raw `source` column; CDS views use
`A.<source> as <target>`. Trace transitively through all nodes.

This also governs `currency_conversion()` parameters: resolve `<referenceDate>`,
`<sourceCurrency>`, `<targetCurrency>` attribute names via the mapping trace.
See `cds-views.instructions.md` §5.4 for the correct syntax (note: parameter
is `exchange_rate_date`, NOT `conversion_date`; literal currencies require
`cast('USD' as abap.cuky(5))`; MANDT must be projected in the source view).

### Phase 3: Generate CDS DDL Files

For each view in the stack, emit a `.cds.ddl` file following the exact syntax
in `cds-views.instructions.md` § 1.

**Critical syntax rules** (the agent must verify every generated view):

1. Annotations come BEFORE `define view`, in the documented order.
2. `@AbapCatalog.sqlViewName` value is ≤ 16 characters, uppercase.
3. `define view` (NOT `define view entity`).
4. Parameters declared with `with parameters` and typed with `abap.<type>`.
5. SELECT list enclosed in `{ }` (curly braces).
6. Fields comma-separated; last field has NO trailing comma.
7. `key` keyword for key fields.
8. Table aliases used consistently (e.g., `A.FIELD`, never bare `FIELD`).
9. `:P_NAME` for parameter references in WHERE/expressions.
10. `$parameters.P_NAME` for passing parameters between views.
11. No semicolons after the WHERE clause (the DDL ends after the last clause).
12. `<>` for not-equal (not `!=`).
13. String literals in single quotes: `'value'`.
14. ALL field names in UPPER CASE.

### Phase 4: Generate Documentation

Create `<CalcViewId>_Documentation.md` containing:

1. **Summary**: 2-3 sentence description of the calculation view's purpose.
2. **Data Flow Diagram** (mermaid):
   ```
   ```mermaid
   flowchart TD
       <TABLE1>[<TABLE1>] --> ZTF_1[ZTF_<TABLE1>_<SFX>]
       ZTF_1 --> ZBV_1[ZBV_<TABLE1>_<SFX>]
       <TABLE2>[<TABLE2>] --> ZTF_2[ZTF_<TABLE2>_<SFX>]
       ZTF_2 --> ZBV_2[ZBV_<TABLE2>_<SFX>]
       ZBV_1 --> ZOV[ZOV_<MEANINGFULNAME>]
       ZBV_2 --> ZCV[ZCV_<MEANINGFULNAME>]
       ZCV --> ZOV
   ```
   ```

   > **Important:** Build the mermaid diagram from the actual node graph
   > extracted in Phase 1. The diagram above is a structural pattern showing
   > the layering (table → TF → BV → CV/OV). The actual diagram will have
   > as many nodes as the input calculation view requires.
3. **Generated Files** table with CDS entity name, SQL view name, and purpose.
4. **Parameters** table mapping HANA variable → CDS parameter.
5. **Source-Name Resolution** table explaining the synonym-to-table mapping.
6. **Architect Review** — single consolidated section listing ALL items needing
   manual attention: unsupported functions, currency conversion, excluded
   calculations, with original formulas for architect reference.
7. **Activation Order** and **Migration Checklist**.

Do NOT scatter warnings/issues across multiple sections. The **Architect Review**
section is the single place where the user goes to understand what needs manual work.

### Phase 5: Produce Migration Plan

The migration plan is a structured summary (JSON or markdown) containing:

```
migrationPlan:
  sourceFile: "<CalcViewId>.hdbcalculationview"
  viewId: "<CalcViewId>"
  views:
    - cdsEntity: "ZBV_<SYNONYM>"
      sqlViewName: "<derived, letters only, ≤16 chars>"
      label: "<TABLE> Base - <description>"
      businessPurpose: "1:1 base view on ZTF_<SYNONYM> with filters..."
      sourceTable: "ZTF_<SYNONYM>"
    - cdsEntity: "ZCV_<MEANINGFULNAME>"
      sqlViewName: "<derived>"
      label: "<description>"
      businessPurpose: "Composite join of base views..."
    - cdsEntity: "ZOV_<MEANINGFULNAME>"
      sqlViewName: "<derived>"
      label: "<description>"
      businessPurpose: "Consumption view with aggregation..."
  parameters:
    - hanaId: "<PARAM_NAME>"
      cdsName: "P_<PARAM_NAME>"
      cdsType: "abap.<type>"
      selectionType: "SingleValue"
    - hanaId: "<RANGE_PARAM>"
      cdsNames: ["P_<RANGE_PARAM>_LOW", "P_<RANGE_PARAM>_HIGH"]
      cdsType: "abap.char(n)"
      selectionType: "Range"
  warnings:
    - code: "<WARNING_CODE>"
      severity: "<high|medium|low>"
      message: "<description of what was detected>"
  architectReview:
    - item: "<Topic>"
      reason: "<Why it needs manual attention>"
```

> **Important:** The migration plan must be derived entirely from the parsed
> input file. The structure above is a template — the actual plan will have
> as many views, parameters, and warnings as the input requires.
```

### Phase 6: Project-Level Documentation (After All Views)

After processing **all** calculation views in a migration batch, generate a
single `PROJECT_Migration_Documentation.md` in the `tmp/` root directory.

This aggregates all individual view documentation into a single architect
reference. Required sections:

1. **Executive Summary** — artifact counts by type, migration status.
2. **Architecture Overview** — 4-layer model diagram and hard rules.
3. **Overall Data Flow** — single mermaid diagram of ALL artifacts with
   dependency edges, grouped by layer.
4. **Activation Order** — sequential phases:
   - Phase 1: CDS table functions (no dependencies, any order)
   - Phase 2: AMDP classes (depend on Phase 1 — `FOR TABLE FUNCTION ZTF_...`)
   - Phase 3: Base views (depend on Phase 1)
   - Phase 4: Composite views (ordered by inter-CV dependencies)
   - Phase 5+: Consumption views in dependency tiers
5. **Shared Artifacts Registry** — all TF/BV/CV/OV consumed by multiple views.
6. **SQL View Name Registry** — all names with lengths, for collision checking.
7. **Schema Mapping** — suffix-to-schema table, flagging unknowns.
8. **Consolidated Architect Review** — all review items by category.
9. **Documentation-Only Views** — blocked views with reasons and path forward.
10. **Generated Files Inventory** — HANA view → CDS files mapping.
11. **Recommended Implementation Sequence** — step-by-step activation guide.
12. **Migration Checklist** — actionable checkboxes.

See `copilot-instructions.md` § Project Documentation for full details.

---

## Structural Patterns

The following patterns show the **structure** of each CDS view layer.
The agent must derive all field names, parameters, filters, join conditions,
and calculated columns from the actual input file.

### Pattern: Base View (parameterized)

```abap
@AbapCatalog.sqlViewName: '<SQLNAME>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '<TABLE> Base - <description>'
@Metadata.ignorePropagatedAnnotations: true
@Analytics.dataExtraction.enabled: true
define view ZBV_<SYNONYM>
  with parameters
    P_<PARAM> : abap.<type>
  as select from ZTF_<SYNONYM>
    ( P_<PARAM> : $parameters.P_<PARAM> ) as A
{
    key A.<KEY_FIELD1>,
    key A.<KEY_FIELD2>,
        A.<FIELD1>,
        A.<FIELD2>,
        <cds_expression> as <CC_NAME>,       // emit_cds_expr
        A.<AMDP_COMPUTED_COL>                 // emit_in_amdp (from TF)
}
where A.<DATE_FIELD> <= :P_<PARAM>
  and A.<FIELD_A> = '<VALUE>'
```

### Pattern: Base View (static filters only)

```abap
@AbapCatalog.sqlViewName: '<SQLNAME>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '<TABLE> Base - <description>'
@Metadata.ignorePropagatedAnnotations: true
@Analytics.dataExtraction.enabled: true
define view ZBV_<SYNONYM>
  as select from ZTF_<SYNONYM> as A
{
    key A.<KEY_FIELD1>,
    key A.<KEY_FIELD2>,
        A.<FIELD1>
}
where A.<FIELD_A> = '<VALUE>'
  and A.<FIELD_B> = '<VALUE>'
```

### Pattern: Composite View (join)

```abap
@AbapCatalog.sqlViewName: '<SQLNAME>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '<description>'
@Metadata.ignorePropagatedAnnotations: true
@Analytics.dataExtraction.enabled: true
define view ZCV_<MEANINGFULNAME>
  as select from ZBV_<SYNONYM_A> as A
    left outer join ZBV_<SYNONYM_B> as B on A.<JOIN_KEY> = B.<JOIN_KEY>
{
    key A.<KEY_FIELD>,
    key B.<KEY_FIELD>,
        A.<FIELD1>
}
```

### Pattern: Consumption View (aggregation)

```abap
@AbapCatalog.sqlViewName: '<SQLNAME>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '<description>'
@Metadata.ignorePropagatedAnnotations: true
@Analytics.dataExtraction.enabled: true
define view ZOV_<MEANINGFULNAME>
  with parameters
    P_<PARAM> : abap.<type>
  as select from ZBV_<SYNONYM>
    ( P_<PARAM> : $parameters.P_<PARAM> ) as A
    left outer join ZCV_<COMPOSITE> as B
      on A.<JOIN_KEY1> = B.<JOIN_KEY1>
     and A.<JOIN_KEY2> = B.<JOIN_KEY2>
{
    key A.<KEY_FIELD1>,
    key A.<KEY_FIELD2>,
        B.<LOOKUP_FIELD>,
        A.<ATTR_FIELD>,
        A.<CURRENCY_KEY>,
        @Semantics.amount.currencyCode: '<CURRENCY_KEY>'
        sum(A.<AMOUNT_FIELD>) as <AMOUNT_FIELD>
}
where B.<FIELD> <> ''
group by
    A.<KEY_FIELD1>, A.<KEY_FIELD2>, B.<LOOKUP_FIELD>,
    A.<ATTR_FIELD>, A.<CURRENCY_KEY>
```

> **Important:** These patterns illustrate the CDS DDL structure for each
> layer. The number of views, fields, joins, filters, parameters, and
> calculated columns will vary for every input file. The agent must build
> the view stack from the parsed node graph — not from these patterns.

---

## Validation Checklist

After generating all views, verify:

| Check                    | Action                                              |
|--------------------------|-----------------------------------------------------|
| `groupByCheck`           | Every non-aggregated field in SELECT is in GROUP BY  |
| `parametersDeclared`     | Every `:p_` reference is in `with parameters`        |
| `parametersPropagated`   | Composite views pass params via `$parameters`        |
| `sqlViewNameLength`      | ≤ 16 chars, unique across all generated views        |
| `typeConsistency`        | Date comparisons use consistent types                |
| `substringIndexing`      | HANA `midstr` is 1-based; CDS `substring` is 1-based |
| `predicateTransform`     | `IN(...)` converted to `OR` expressions              |
| `sourceResolution`       | Suffixed names resolved and documented               |
| `noHanaTypes`            | No NVARCHAR/INTEGER/DATE in CDS — only abap.* (except s_mandt) |
| `curlyBraces`            | SELECT list enclosed in `{ }`                        |
| `noTrailingComma`        | Last field in SELECT has no comma                    |
| `aliasConsistency`       | All fields prefixed with table alias                 |
| `clientField`            | Every table function has MANDT/RCLNT as first field  |
| `upperCaseFields`        | All field names in ALL CAPS                          |
| `amdpCalcFields`         | `emit_in_amdp` columns computed in AMDP, returned via TF |
| `amdpSingleTable`        | Every AMDP class has exactly ONE `RETURN SELECT … FROM <schema>.<table>` — no joins, no sub-selects, no temp tables |
| `baseViewSingleSource`   | Every `ZBV_` selects from exactly ONE `ZTF_` — no joins  |
| `joinsInCDS`             | All joins happen in `ZCV_` or `ZOV_` views, never in AMDP |
| `viewLayerPrefix`        | Final multi-table output uses `ZOV_` or `ZCV_` prefix, never `ZBV_` |
| `calcViewDataSource`     | Data sources that are other calculation views reference the migrated CDS entity, not a new `ZTF_` |

---

## Warning Codes

| Code                     | Severity | Trigger                                    |
|--------------------------|----------|--------------------------------------------|
| `CURRENCY_CONVERSION`    | high     | currencyConversion element with custom tables |
| `EMIT_IN_AMDP`           | medium   | Functions computed in AMDP SQLScript          |
| `UNSUPPORTED_FUNCTION`   | high     | Functions not available in CDS or AMDP        |
| `MANUAL_MULTI_VALUE`     | medium   | MultiValue selection type                  |
| `GROUP_BY_MISMATCH`      | high     | Missing columns in GROUP BY                |
| `PARAMETER_PROPAGATION`  | medium   | Parameter not passed through view chain    |
| `SOURCE_NAME_RESOLUTION` | low      | Table name suffix was stripped             |
| `EMIT_WITH_REVIEW`       | low      | TO_NVARCHAR/TO_DATE mapped with assumptions |

---

## Output Files

All files are written to `tmp/<CalcViewId>/`:

```
tmp/<CalcViewId>/
  ZTF_<SYNONYM1>.cds.ddl          -- one per table (CDS table function DDL)
  ZCL_<SYNONYM1>.abap             -- one per table (AMDP class)
  ZTF_<SYNONYM2>.cds.ddl
  ZCL_<SYNONYM2>.abap
  ZBV_<SYNONYM1>.cds.ddl          -- one per table (base view)
  ZBV_<SYNONYM2>.cds.ddl
  ZCV_<MEANINGFULNAME>.cds.ddl    -- one per join (composite view)
  ZOV_<MEANINGFULNAME>.cds.ddl    -- consumption view
  <CalcViewId>_Documentation.md
```

The actual number of files depends on the calculation view's data sources
and node structure. Every table gets a ZTF_ + ZCL_ + ZBV_ triple.

No deployment scripts, connection files, environment templates.
