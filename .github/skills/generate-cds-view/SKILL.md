---
name: generate-cds-view
description: 'Emit syntactically correct ABAP CDS DDL files (v7.51) for S/4HANA. Generates table functions, AMDP classes, base views, composite views, and consumption views with full validation. Use when generating or emitting CDS DDL output files.'
---

# Skill: generate-cds-view

Emit syntactically correct ABAP CDS DDL (v7.51) for one or more views based on
the extraction and translation performed by `translate-calculation-view`.

---

## Prerequisites

Read before generating any DDL:
1. `.github/instructions/cds-views.instructions.md` — **authoritative syntax rules**
2. `.github/instructions/table-functions.instructions.md` — table function DDL, AMDP, client fields
3. `.github/skills/translate-calculation-view/SKILL.md` — for migration plan structure

---

## Input

The generator receives:
- A list of views to generate (from the translation phase), each containing:
  - CDS entity name, SQL view name, label
  - Source table/view, aliases
  - Fields (with key flag, alias, semantic annotations)
  - Parameters (with types)
  - Filters (already translated to CDS syntax)
  - Calculated fields (CDS expressions)
  - Aggregations (SUM, COUNT, etc.)
  - Join definitions (type, ON conditions)
  - Business purpose description

---

## Output

For each view, emit a `.cds.ddl` file under `tmp/<CalcViewId>/`.

---

## Generation Rules

### Rule 1: Exact DDL Structure

Every generated view MUST follow this structure exactly:

```abap
@AbapCatalog.sqlViewName: '<SQL_NAME>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '<label>'
@Metadata.ignorePropagatedAnnotations: true
@Analytics.dataExtraction.enabled: true
define view <EntityName>
  with parameters                           // only if parameters exist
    <p1> : <type1>,                         // comma between params
    <p2> : <type2>                          // no comma after last param
  as select from <source> as <alias>        // must have alias
    <join clause>                           // if joins exist
{
    key <alias>.<FIELD1>,
        <alias>.<FIELD2>,
        <expression> as <ALIAS_NAME>        // no comma after last field
}
where <conditions>                          // if filters exist
group by <field_list>                       // if aggregation exists
```

### Rule 2: NEVER Use These

| Forbidden                     | Correct Alternative                |
|-------------------------------|------------------------------------|
| `define view entity`          | `define view`                      |
| `NVARCHAR`, `INTEGER`, `DATE` | `abap.char()`, `abap.int4`, `abap.dats` |
| `!=`                          | `<>`                               |
| `$$PARAM$$`                   | `:P_PARAM`                         |
| `param = :value` (in DDL)     | `param : $parameters.value`        |
| `TO_NVARCHAR()`, `TO_DATE()`  | `cast()` or remove if unnecessary  |
| Semicolons at end of DDL      | No semicolons                      |
| Bare field names (no alias)   | `A.FIELD` with table alias         |
| `IN ('a','b')`                | `= 'a' or = 'b'`                  |
| Lowercase field names          | ALL CAPS: `RBUKRS`, `BELNR`        |

### Rule 3: SQL View Name

Compute `@AbapCatalog.sqlViewName` using:
1. Derive a concise abbreviation from the CDS entity name.
2. Uppercase and keep only `[A-Z]` (**letters only** — no digits, underscores, or symbols).
3. Truncate to 16 characters.
4. If collision, replace last 2 chars with a letter-based suffix.
5. Must start with a letter.

### Rule 4: Parameter Handling

- Declare parameters with `with parameters`.
- Type parameters with `abap.<type>` (no HANA types).
- Reference in WHERE/expressions with `:P_NAME`.
- Pass between views with `$parameters.P_NAME`:
  ```abap
  as select from ZBV_<SYNONYM>
    ( P_<PARAM> : $parameters.P_<PARAM> ) as A
  ```
- After `:`, no space before `$parameters`.
- Parameters in the consuming view's `with parameters` must include all
  parameters it needs to pass to child views.
- **CRITICAL**: Parameters can only appear on the **right side** of WHERE
  comparisons. `A.FIELD = :P_NAME` is valid. `:P_NAME = ''` is NOT valid.

### Rule 5: Aggregation

- All `sum()`, `min()`, `max()`, `avg()`, `count()` fields MUST have aliases.
- ALL non-aggregated fields MUST be in `group by`.
- `group by` lists fields without aliases and without table prefix for
  aggregated-from-join scenarios — match exactly how they appear in SELECT.

Correct pattern:
```abap
{
    key A.<KEY_FIELD>,
        A.<CURRENCY_KEY>,
        @Semantics.amount.currencyCode: '<CURRENCY_KEY>'
        sum(A.<AMOUNT_FIELD>) as <AMOUNT_FIELD>
}
group by A.<KEY_FIELD>, A.<CURRENCY_KEY>
```

### Rule 6: Joins

```abap
  as select from <source1> as A
    left outer join <source2> as B
      on A.FIELD1 = B.FIELD1
     and A.FIELD2 = B.FIELD2
```

- Parameterized left side: the parameterized call goes in the `select from`:
  ```abap
  as select from ZBV_<SYNONYM>( P_<PARAM> : $parameters.P_<PARAM> ) as A
    left outer join ZBV_<SYNONYM2> as B on A.<KEY> = B.<KEY>
  ```
- Non-parameterized views are referenced by name directly.

### Rule 7: Currency/Amount Annotations

For every currency amount field, add the semantic annotation before the field:
```abap
    @Semantics.amount.currencyCode: '<CURRENCY_KEY>'
    sum(A.<AMOUNT_FIELD>) as <AMOUNT_FIELD>,
    @Semantics.currencyCode: true
    A.<CURRENCY_KEY>
```

The `currencyCode` value must reference the field's alias name (UPPER CASE),
and the currency key field should be annotated with `@Semantics.currencyCode: true`.

For hardcoded currency literals (e.g. a fixed group currency), use `abap.cuky(5)` — NOT `abap.char(5)`:
```abap
    @Semantics.currencyCode: true
    cast( 'USD' as abap.cuky(5) ) as CC_GROUP_CURRENCY
```

### Rule 7a: FX Ratio Arithmetic (Group Currency Conversion without TCURR)

When a HANA calc view computes group-currency amounts via ratio math
(e.g. `AMOUNT × KSL/WSL`), use the validated DEC-safe pattern:

```abap
cast( cast( A.AMOUNT as abap.dec(22,2) )
    * cast( division( B.KSL, B.WSL, 8 ) as abap.dec(9,8) )
  as abap.curr(23,2) )
```

See `cds-views.instructions.md` §5.2.1 for DEC limit rules and forbidden alternatives.
Apply `decimal_shift()` to AMOUNT/BASE_AMOUNT inline in the final ZOV; the ratio
operates on raw values (shift factors cancel).

### Rule 8: Table Function and AMDP Generation

For each **raw table (synonym)** referenced in the calculation view, generate:

**CRITICAL CONSTRAINTS:**
- Table functions and AMDP classes are EXCLUSIVELY for raw database tables.
- **NEVER** create a `ZTF_`/`ZCL_` for joins, composite logic, or other
  calculation views. When a data source is another calculation view, reference
  its already-migrated CDS entity directly in a `ZCV_` or `ZOV_` view.
- Each AMDP method body is exactly ONE `RETURN SELECT … FROM <schema>.<table>`.
  **No joins, sub-selects, temp tables, variable declarations, or multi-table logic.**
- All joins between tables happen in CDS composite (`ZCV_`) or consumption
  (`ZOV_`) views — **never** in AMDP classes.

1. **CDS Table Function DDL** (`ZTF_<SYNONYM>.cds.ddl`):
   ```abap
   @EndUserText.label: 'Table Function for <TABLE>'
   define table function ZTF_<SYNONYM>
     returns {
       MANDT  : s_mandt;
       FIELD1 : abap.char(n);
       FIELD2 : abap.numc(n);
     }
     implemented by method ZCL_<SYNONYM>=>ZMETH_<SYNONYM>;
   ```
   - `MANDT : s_mandt;`, `RCLNT : s_mandt;`, or `CLIENT : s_mandt;` is ALWAYS
     the **first** field (use the correct name for the table — see
     `.github/instructions/table-functions.instructions.md` § 2 for the
     known client field exceptions list)
   - `returns { }` uses **semicolons** (not commas)
   - No `@AbapCatalog.sqlViewName` annotation
   - No `key` keyword
   - ALL field names in UPPER CASE
   - **ALL key fields** of the table MUST be included
   - Field names MUST match the **exact database column names** (never rename
     or alias at TF layer — see column naming fidelity rules)
   - Field lengths MUST match the actual database column lengths
   - Include `emit_in_amdp` calculated columns in the returns block
   - If computed columns need parameters, add `with parameters` before `returns`
   - Only `emit_in_amdp`-classified formulas go into TF/AMDP. CDS-available
     functions (`CASE`, `LEFT`, `instr`, `coalesce`) belong in CDS views.
     For CASE WHEN restrictions, see `cds-views.instructions.md` § 5.6.

2. **AMDP Class** (`ZCL_<SYNONYM>.abap`):
   ```abap
   CLASS ZCL_<SYNONYM> DEFINITION
     PUBLIC FINAL CREATE PUBLIC.
     PUBLIC SECTION.
       INTERFACES if_amdp_marker_hdb.
       CLASS-METHODS ZMETH_<SYNONYM>
         FOR TABLE FUNCTION ZTF_<SYNONYM>.
   ENDCLASS.

   CLASS ZCL_<SYNONYM> IMPLEMENTATION.
     METHOD ZMETH_<SYNONYM> BY DATABASE FUNCTION
       FOR HDB
       LANGUAGE SQLSCRIPT
       OPTIONS READ-ONLY.
       RETURN SELECT
         MANDT,
         FIELD1,
         FIELD2,
         DAYNAME(BUDAT) AS CC_DAY_NAME
       FROM <SCHEMA>.<TABLE>;
     ENDMETHOD.
   ENDCLASS.
   ```
   - Client field (MANDT, RCLNT, or CLIENT) is the first column in SELECT
     (use the correct name for the table — see client field exceptions list)
   - Schema derived from suffix: `_X40` → `SAPX40_R`
   - `emit_in_amdp` columns computed using native HANA SQLScript functions
   - ALL field names in UPPER CASE
   - **ALL key fields** of the table MUST be included in the SELECT
   - Column names MUST match the **exact database column names** (never use
     aliases from calculation view nodes)
   - Only `emit_in_amdp`-classified functions go in AMDP. CDS-available
     functions belong in CDS views (see `cds-views.instructions.md` § 5.6, § 6).
   - **HARD CONSTRAINT:** The AMDP body MUST be a single `RETURN SELECT … FROM
     <schema>.<table>`. No joins, no sub-selects, no temp tables.

### Rule 9: Architect Review Placeholders

For calculations classified as `requires_review`:
- Add a `-- TODO: requires architect review` comment in the CDS view.
- Document in the **Architect Review** section of `<CalcViewId>_Documentation.md`.

For calculations classified as `emit_in_amdp`:
- Compute them in the AMDP SQLScript (Rule 8).
- Add the columns to the table function `returns {}` block.
- The base view simply selects the pre-computed columns.
- Emit `EMIT_IN_AMDP` warning (medium severity).

Do NOT place `requires_review` logic in AMDP. Only `emit_in_amdp` classified
formulas (using DAYNAME, DAYOFYEAR, LAST_DAY, ROW_NUMBER, etc.) go into AMDP.

### Rule 10: Documentation File

Generate `<CalcViewId>_Documentation.md` with:

```markdown
# <CalcViewId> — Migration Documentation

## Purpose
<2-3 sentence business purpose>

## Data Flow
```mermaid
flowchart TD
    <diagram>
```

## Generated Views

| # | File | CDS Entity | SQL View Name | Purpose |
|---|------|------------|---------------|---------|
| 1 | ZTF_<SYNONYM>.cds.ddl | ZTF_<SYNONYM> | n/a | Table function for <TABLE> |
| 2 | ZCL_<SYNONYM>.abap | ZCL_<SYNONYM> | n/a | AMDP class for <TABLE> |
| 3 | ZBV_<SYNONYM>.cds.ddl | ZBV_<SYNONYM> | <SQLNAME> | Base view on <TABLE> |
| ... | ... | ... | ... | ... |

## Parameters

| HANA Variable | CDS Parameter | Type | Selection |
|---------------|---------------|------|-----------|
| <PARAM_NAME> | P_<PARAM_NAME> | abap.<type> | <SelectionType> |
| ... | ... | ... | ... |

## Warnings

| Severity | Code | Description |
|----------|------|-------------|
| high | CURRENCY_CONVERSION | ... |
| medium | EMIT_IN_AMDP | ... |
| high | UNSUPPORTED_FUNCTION | ... |

## Architect Review
<consolidate ALL items needing manual attention:
unsupported functions, currency conversion, excluded calculations,
with original formulas and recommended approaches>

## Activation Order
<numbered list in dependency order>

## Migration Checklist
<actionable checklist for the architect>
```

---

## Validation (Post-Generation)

After emitting all files, run these checks:

1. **Parse check**: Visually confirm every DDL has `@AbapCatalog.sqlViewName`
   as the first annotation, `define view` (not `entity`), curly braces around
   SELECT list, and no HANA types.

2. **GROUP BY check**: For every view with aggregation, list SELECT fields and
   GROUP BY fields — they must match (excluding aggregated fields).

3. **Parameter chain check**: Trace each parameter from consumption view down
   to base view. Every intermediate view must declare and pass it.

4. **SQL view name check**: Each name ≤ 16 chars, unique, starts with letter.

5. **Cross-reference check**: Every view referenced in a `select from` or
   `join` must have a corresponding `.cds.ddl` file.

6. **AMDP single-table check**: Every AMDP class has exactly ONE
   `RETURN SELECT … FROM <schema>.<table>` — no joins, no sub-selects,
   no temp tables, no variable assignments.

7. **Base view single-source check**: Every `ZBV_` selects from exactly ONE
   `ZTF_` — no joins to other views or tables.

8. **Joins-in-CDS check**: All joins happen in `ZCV_` or `ZOV_` views,
   never in AMDP classes.

9. **View layer prefix check**: Final multi-table output uses `ZOV_` or
   `ZCV_` prefix, never `ZBV_`.

10. **Calc view data source check**: Data sources that are other calculation
    views reference the migrated CDS entity, not a new `ZTF_`.

11. **Shared artifact no-duplicates check**: No duplicate TF/AMDP/BV files
    exist for the same raw table across the `tmp/` output directory.

12. **SQL view name uniqueness check**: All `@AbapCatalog.sqlViewName` values
    are unique across the entire project (check the SQL view name registry).

Emit any validation failures as warnings in the documentation.

---

## Complete Example — `.cds.ddl` File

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
        A.<CURRENCY_KEY>,
        @Semantics.amount.currencyCode: '<CURRENCY_KEY>'
        A.<AMOUNT_FIELD>,
        <cds_expression> as <CC_NAME>,       // emit_cds_expr calculated column
        A.<AMDP_COMPUTED_COL>                 // emit_in_amdp (pre-computed in TF)
}
where A.<DATE_FIELD> <= :P_<PARAM>
  and A.<FIELD_A> = '<VALUE>'
```

> **Important:** This is a structural template. The agent must substitute
> actual field names, parameters, filters, and calculated columns from
> the parsed input file. The number of fields and complexity of WHERE
> clauses will vary for every input.

---

## Safety

- No deployment artifacts. Files are for manual ADT import.
- No credentials or connection strings.
- All `-- TODO:` comments for items requiring manual work.
- Migration plan recorded for traceability.

---

## Shared Artifact De-duplication

When generating CDS output for multiple calculation views in a batch:

1. **Before creating any TF/AMDP/BV**, check the shared artifact registry and
   scan `tmp/` for existing files. If `ZTF_<SYNONYM>`, `ZCL_<SYNONYM>`, and
   `ZBV_<SYNONYM>` already exist, **do not create duplicates**.
2. **Reference existing BVs** directly in the new composite/consumption view.
3. **If additional fields are needed** by the new consumer, update the existing
   TF/AMDP/BV to include them (append only — never remove or rename fields).
4. **Record the new consumer** in the shared artifact registry.
5. **Verify SQL view name uniqueness** against the SQL view name registry before
   assigning any new `@AbapCatalog.sqlViewName`.

---

## Project Documentation Generation

After all individual views have been processed, generate
`tmp/PROJECT_Migration_Documentation.md` containing:

1. **Executive Summary** — counts by artifact type, migration status.
2. **Architecture Overview** — 4-layer model with hard rules.
3. **Overall Data Flow** — mermaid diagram of ALL artifacts grouped by layer.
4. **Activation Order** — phased tables (TF → AMDP → BV → CV → OV tiers).
5. **Shared Artifacts Registry** — entities consumed by multiple views.
6. **SQL View Name Registry** — all names with CDS entity and length.
7. **Schema Mapping** — suffix → schema, including unknown flags.
8. **Consolidated Architect Review** — all review items by category.
9. **Documentation-Only Views** — blocked views with reasons.
10. **Generated Files Inventory** — HANA view → CDS files mapping.
11. **Recommended Implementation Sequence** — step-by-step guide.
12. **Migration Checklist** — actionable checkboxes.

See `copilot-instructions.md` § Project Documentation for full section specs.
