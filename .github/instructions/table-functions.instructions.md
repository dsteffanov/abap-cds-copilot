---
description: 'CDS table function and AMDP class generation rules. Covers cross-schema access, client fields, computed columns, schema derivation, and AMDP SQLScript templates.'
---

# Instruction: CDS Table Functions and AMDP Classes

Use when: generating CDS table functions and AMDP classes for cross-schema
table access as part of the HANA-to-CDS migration pipeline.

This file is the **authoritative reference** for table function DDL syntax,
AMDP class templates, client field handling, calculated field placement, and
schema derivation.

---

## 1. Purpose

Every **raw table (synonym)** referenced in a HANA calculation view MUST have:
1. A **CDS table function** (`ZTF_`) — defines the return structure
2. An **AMDP class** (`ZCL_`) — implements the SQLScript SELECT
3. A **base view** (`ZBV_`) — consumes the table function

The AMDP layer runs native SQLScript on HANA, which means it supports
functions that are NOT available in ABAP CDS views (e.g., `DAYNAME`,
`DAYOFYEAR`, `LAST_DAY`, `WEEKDAY`). This makes it the ideal place to
compute calculated attributes that use these functions.

**CRITICAL CONSTRAINT — Single-Table Rule:**
- Table functions and AMDP classes are EXCLUSIVELY for wrapping **one raw
  database table**. Each AMDP method body MUST be a single
  `RETURN SELECT … FROM <schema>.<table>` statement.
- **NEVER** put joins, sub-selects, temporary tables, variable assignments,
  or multi-table logic inside an AMDP class.
- **NEVER** create a `ZTF_`/`ZCL_` for data sources that are other calculation
  views or CDS views. Those are referenced directly in composite (`ZCV_`) or
  consumption (`ZOV_`) views at the CDS layer.
- All joins between tables MUST happen in CDS composite views (`ZCV_`) or
  consumption views (`ZOV_`), **never** in AMDP.

---

## 2. Client Field Rule (MANDT / RCLNT)

**Every** CDS table function `returns` block MUST include the SAP client field
as the **first** attribute.

- The field name depends on the source table: use `MANDT` or `RCLNT` exactly
  as the table defines it.
- The type is always `s_mandt` (an ABAP Dictionary data element, NOT `abap.clnt`).
- The AMDP SELECT must also include the client field as the first column.

### How to determine the client field name

1. Check the table’s key fields in the HANA calculation view’s attribute mappings.
2. Most SAP tables use `MANDT`.
3. S/4HANA Universal Journal tables (ACDOCA, ACDOCP, ACDOCU) use `RCLNT`.
4. Business Partner tables (BUT000, BUT0BK, BUT0ID, etc.) use `CLIENT`.
5. When in doubt, look at the first key field of the table in the HANA data source.

**Known client field exceptions (non-MANDT tables):**

| Table Pattern | Client Field | Notes |
|---------------|-------------|-------|
| ACDOCA, ACDOCP, ACDOCU | `RCLNT` | S/4HANA Universal Journal |
| BUT000, BUT0BK, BUT0ID, BUT0IS, BUT0VP | `CLIENT` | Business Partner tables |
| BP*, BUP* | `CLIENT` | Business Partner related |

The agent MUST NOT default to `MANDT` without verifying. If the table is in
the known exceptions list, use the correct client field name. If uncertain,
emit a `CLIENT_FIELD_UNKNOWN` warning (medium severity) noting that the
client field name needs verification.

**Example entries:**
```
RCLNT  : s_mandt;   -- for tables like ACDOCA that use RCLNT
CLIENT : s_mandt;   -- for Business Partner tables (BUT000, etc.)
MANDT  : s_mandt;   -- for most other SAP tables (BKPF, SKAT, LFA1, etc.)
```

---

## 3. CDS Table Function DDL Syntax

Generic skeleton (replace `<...>` placeholders with actual names/types):

```abap
@EndUserText.label: 'Table Function for <TABLE>'
define table function ZTF_<SYNONYM>
  returns {
    <CLIENT_FIELD> : s_mandt;
    <FIELD1>       : abap.<type1>;
    <FIELD2>       : abap.<type2>;
  }
  implemented by method ZCL_<SYNONYM>=>ZMETH_<SYNONYM>;
```

### Syntax Rules

| Rule | Detail |
|------|--------|
| Keyword | `define table function` (NOT `define view`) |
| Field separator | Semicolon (`;`) after every field |
| Field names | ALL CAPS |
| Client field | First field, typed as `s_mandt` |
| No `key` keyword | Table functions do not use `key` |
| No `@AbapCatalog.sqlViewName` | Table functions don't create DB views |
| Statement end | Semicolon after `implemented by method CLASS=>METHOD;` |
| Parameters | Optional: `with parameters P_NAME : type` before `returns` |

### Table Function with Parameters

When the AMDP method needs input parameters (e.g., for computed calculated
columns that depend on user-supplied values):

```abap
@EndUserText.label: 'Table Function for <TABLE>'
define table function ZTF_<SYNONYM>
  with parameters
    P_<PARAM_NAME> : abap.<type>
  returns {
    <CLIENT_FIELD>          : s_mandt;
    <FIELD1>                : abap.<type1>;
    <COMPUTED_COLUMN>       : abap.<type2>;
  }
  implemented by method ZCL_<SYNONYM>=>ZMETH_<SYNONYM>;
```

---

## 4. AMDP Class Template

Generic skeleton:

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
      <CLIENT_FIELD>,
      <FIELD1>,
      <FIELD2>
    FROM <SCHEMA>.<TABLE>;
  ENDMETHOD.
ENDCLASS.
```

**HARD CONSTRAINT:** The AMDP method body MUST contain exactly ONE statement:
`RETURN SELECT … FROM <schema>.<table>;`. This single SELECT may include
`emit_in_amdp` computed columns (e.g., `DAYNAME(BUDAT) AS CC_DAY_NAME`),
but it MUST read from exactly ONE table. The following are FORBIDDEN:
- Joins (`JOIN`, `LEFT OUTER JOIN`, etc.)
- Sub-selects (`SELECT … FROM (SELECT …)`)
- Temporary table assignments (`lt_xxx = SELECT …`)
- Variable declarations (`DECLARE …`)
- Multiple `SELECT` statements
- References to other CDS views or SQL view names

If the HANA calculation view has join logic, that logic belongs in CDS
composite views (`ZCV_`) or consumption views (`ZOV_`), NOT in AMDP.

### AMDP with Calculated Columns

When formulas use HANA-native functions not available in CDS (like `DAYNAME`,
`DAYOFYEAR`, `LAST_DAY`), compute them in the AMDP method:

```abap
    RETURN SELECT
      <CLIENT_FIELD>,
      <FIELD1>,
      <DATE_FIELD>,
      ADD_DAYS(<DATE_FIELD>, -1 * DAYOFYEAR(<DATE_FIELD>) + 1) AS CC_FIRST_DAY,
      LAST_DAY(<DATE_FIELD>) AS CC_MONTH_END_DATE,
      DAYNAME(<DATE_FIELD>) AS CC_DAY_NAME
    FROM <SCHEMA>.<TABLE>;
```

The CDS base view then simply selects these pre-computed columns:

```abap
define view ZBV_<SYNONYM>
  as select from ZTF_<SYNONYM> as A
{
    key A.<KEY_FIELD>,
        A.<FIELD1>,
        A.CC_FIRST_DAY,
        A.CC_MONTH_END_DATE,
        A.CC_DAY_NAME
}
```

> **Important:** The calculated column names, formulas, and types shown above
> are only illustrations. Always derive the actual computed columns from the
> formulas in the input `.hdbcalculationview` file.

---

## 5. Schema Derivation

The HANA schema is derived from the synonym suffix using the pattern
`SAP<SFX>_R`:

| Synonym Suffix | Schema Name |
|---------------|-------------|
| `_X40` | `SAPX40_R` |
| `_X08` | `SAPX08_R` |
| `_SX0` | `SAPSX0_R` |
| `_X45` | `SAPX45_R` |
| `_X80` | `SAPX80_R` |
| `_X07` | `SAPX07_R` |

General rule: take the characters after `_` in the suffix, prepend `SAP`,
append `_R`.

### Schema Resolution from `.hdbsynonym` Files

When a synonym has **no suffix** (e.g., `LFB1`, `KNB1`, `T030H`), the schema
cannot be derived from the name alone. If the user provides an `.hdbsynonym`
file, look up the synonym entry to extract the schema directly:

```json
"LFB1": { "target": { "object": "LFB1", "schema": "SAPX40_R" } }
```

- If the schema follows `SAP<SFX>_R`, reverse-derive the suffix:
  `SAPX40_R` → suffix `_X40`. Use this for artifact names: `ZTF_LFB1_X40`.
- If the schema does NOT follow `SAP<SFX>_R` (e.g., `MIGADP`, `BW4_XSA`),
  emit `SCHEMA_NON_STANDARD` warning. The architect must determine the
  cross-schema access strategy.
- The `"object"` field gives the real table name in the schema, which may
  differ from the synonym name (e.g., synonym `HRRP_X40` → object `HRRP_NODE`).
  Always use the `"object"` value in the AMDP `FROM <schema>.<table>` clause.

The AMDP SELECT uses the fully qualified name: `FROM <SCHEMA>.<TABLE>`.

---

## 6. Computed Columns Classification

The AMDP layer changes how formulas are classified. Functions that were
previously `requires_review` (because CDS can't handle them) can now be
computed in the AMDP SQLScript:

| HANA Function | Available in CDS? | Available in AMDP? | Classification |
|--------------|-------------------|-------------------|---------------|
| `DAYNAME()` | No | **Yes** | `emit_in_amdp` |
| `DAYOFYEAR()` | No | **Yes** | `emit_in_amdp` |
| `DAYOFWEEK()` | No | **Yes** | `emit_in_amdp` |
| `WEEKDAY()` | No | **Yes** | `emit_in_amdp` |
| `LAST_DAY()` | No | **Yes** | `emit_in_amdp` |
| `ADD_DAYS()` | Yes (`dats_add_days`) | **Yes** | `emit_cds_expr` or `emit_in_amdp` |
| `TO_DATE()` | Limited (`cast`) | **Yes** | `emit_in_amdp` |
| `TO_NVARCHAR()` | Limited (`cast`) | **Yes** | `emit_in_amdp` |
| `ROW_NUMBER()` | No | **Yes** | `emit_in_amdp` |
| `RANK()` | No | **Yes** | `emit_in_amdp` |
| `LAG()` / `LEAD()` | No | **Yes** | `emit_in_amdp` |
| Procedural logic | No | No | `requires_review` |
| Temporary tables | No | No | `requires_review` |

### Updated Formula Classification

| Classification | Where to compute | Examples |
|---|---|---|
| `emit_cds_expr` | CDS view SELECT | `substring`, `concat`, `case`, `coalesce`, `left`, `instr` (LOCATE), `replace` |
| `emit_with_review` | CDS view with TODO | `cast` for type changes |
| `emit_in_amdp` | AMDP SQLScript | `DAYNAME`, `DAYOFYEAR`, `LAST_DAY`, `ROW_NUMBER` |
| `emit_hierarchy` | CDS `define hierarchy` | HANA `inlineHierarchy` or procedural tree traversal |
| `requires_review` | Cannot auto-generate | Procedural logic, temp tables, complex CTEs |

**Calc Column Placement Principle:** Keep the TF/AMDP layer as clean as
possible. Only `emit_in_amdp`-classified functions belong in AMDP. Functions
that have CDS equivalents (`CASE`, `LEFT`, `LOCATE`→`instr`, `COALESCE`,
`CONCAT`, `SUBSTRING`, etc.) MUST be expressed in CDS base view or composite
view, NOT in AMDP. When in doubt, consult the HANA-to-CDS function mapping
table in `cds-views.instructions.md` § 6.

### Placing `emit_in_amdp` Columns

1. Add the computed column to the AMDP `RETURN SELECT` with the original
   HANA formula (these functions work natively in SQLScript).
2. Add the column to the CDS table function `returns { }` block with the
   appropriate `abap.*` type.
3. The base view simply selects the pre-computed column: `A.<CC_COMPUTED_COL>`.
4. If the formula depends on a parameter (e.g., `$$<PARAM>$$`), add
   the parameter to the CDS table function `with parameters` block and
   reference `:P_<PARAM>` in the AMDP SQLScript.

---

## 7. Naming Convention

| Artifact | Pattern | Example |
|----------|---------|---------|
| CDS Table Function | `ZTF_<SYNONYM>` | `ZTF_ACDOCA_X40` |
| AMDP Class | `ZCL_<SYNONYM>` | `ZCL_ACDOCA_X40` |
| AMDP Method | `ZMETH_<SYNONYM>` | `ZMETH_ACDOCA_X40` |

All names are in ALL CAPS and include the original synonym suffix.

---

## 8. Field Names and Column Naming Fidelity

All field names in the table function `returns` block, AMDP SELECT, and
CDS views MUST be in **ALL CAPS**:

```
<FIELD1>, <FIELD2>, <FIELD3>, ...
```

This applies to:
- CDS table function `returns { }` fields
- AMDP class `RETURN SELECT` columns
- CDS view `select { }` fields
- CDS view `where` clauses
- CDS view `group by` clauses
- Calculated field aliases (e.g., `CC_FISCAL_PERIOD`, `CC_DAY_NAME`)

### Column Naming Fidelity (CRITICAL)

The TF/AMDP/BV layer MUST use the **exact column names** as they exist in the
underlying database table. **NEVER** rename, abbreviate, strip underscores, or
otherwise modify column names at the TF/AMDP layer.

**HARD RULES:**
- If the table column is `L_TEXT`, the TF/AMDP MUST use `L_TEXT` — NOT `LTEXT`.
- If the table column is `KUNNR`, the TF/AMDP MUST use `KUNNR` — NOT
  `FACTORED_KUNNR` or any alias from the calculation view layer.
- Column renaming/aliasing that happens in calculation view nodes (via
  `<mapping target="ALIAS" source="REAL_COL"/>`) is a **view-level alias**,
  not a table column rename. The TF/AMDP must always use the **source** column
  name from the actual database table.
- When an `<AttributeMapping>` shows `target="FACTORED_KUNNR" source="KUNNR"`,
  the actual table column is `KUNNR`. The alias `FACTORED_KUNNR` belongs in
  the CDS composite/consumption view layer, NOT in the TF/AMDP.

**How to determine the real column name:**
1. Follow the mapping chain back to the raw data source node.
2. `<input node="TABLE_SYNONYM">` + `<mapping source="X">` → `X` is the real
   table column name.
3. `<mapping target="Y" source="X">` means the node exposes column `X` from
   the table as `Y` in the view model. Use `X` in TF/AMDP, use `Y` only in
   higher CDS layers if needed.

### Non-ABAP-Safe Source Column Names (CRITICAL)

Some HANA tables expose technical column names that are not valid ABAP CDS
identifiers, for example:
- Names containing `/` (e.g., `/1MD/0GACCOUNT`, `/BIC/MYFIELD`)
- Names starting with `_` or a digit (e.g., `_INTERNAL`, `0AMOUNT`)

**When this occurs, apply this transformation to derive a CDS-safe alias:**
1. Replace every `/` character with `_`.
2. If the result still starts with `_` or a digit, replace that leading
   character with `F` (so the alias starts with a letter).
3. The resulting alias must contain only letters, digits, and underscores.

| Original DB column | After step 1 | After step 2 (CDS-safe alias) |
|---|---|---|
| `/1MD/0GACCOUNT` | `_1MD_0GACCOUNT` | `F1MD_0GACCOUNT` |
| `/BIC/MYFIELD`   | `_BIC_MYFIELD`   | `FBIC_MYFIELD` |
| `_INTERNAL`      | `_INTERNAL`      | `FINTERNAL` |
| `0AMOUNT`        | `0AMOUNT`        | `FAMOUNT` |

**Propagation rules:**
1. In AMDP SQLScript, quote the real DB column name and alias it:
   `"<original_column>" AS <CDS_safe_alias>`
2. Use the CDS-safe alias in the table function `returns` block.
3. Use the same CDS-safe alias in `ZBV_` and all consuming `ZCV_`/`ZOV_` views.
4. Document the original → alias mapping in the migration documentation.

This is the only allowed exception to raw-name fidelity: the physical DB column
name is accessed unchanged in SQLScript, while the CDS contract uses a valid
ABAP identifier.

### Column Data Types and Lengths

Field lengths in the TF `returns` block MUST match the actual database table
column definition, NOT lengths inferred from calculation view attributes.

- If the DB column `L_TEXT` is `NVARCHAR(60)`, use `abap.char(60)` — NOT
  `abap.char(40)` even if the calc view displays it differently.
- When in doubt, use the maximum length defined in the table, not a truncated
  length from a calculation view node.

---

## 9. Key Fields

**All key fields** of the source database table MUST be exposed in the table
function, AMDP class, and base view. Key fields are never optional.

**HARD RULES:**
- Identify the table's key fields from the HANA data model or SAP data
  dictionary. Standard SAP tables have well-defined key fields.
- ALL key fields MUST appear in the `returns { }` block of the table function,
  in the `RETURN SELECT` of the AMDP class, and in the base view `select { }`
  list (with `key` keyword).
- The client field (MANDT/RCLNT/CLIENT) is always a key field and always first.
- If the calculation view only uses a subset of key fields, the TF/AMDP/BV
  still MUST include ALL key fields. Consumers may need them for correct joins.
- Do NOT omit key fields just because the calculation view doesn't reference
  them in its viewAttributes. The TF/AMDP/BV is a **reusable** project-wide
  artifact that may be consumed by multiple views.

**Example:** Table `BKPF` has keys `MANDT, BUKRS, BELNR, GJAHR`. Even if a
calculation view only uses `BELNR`, the TF/AMDP/BV must expose all four keys.

---

## 10. Base View Consumption

Base views `select from` the table function, NOT the raw table.

**CRITICAL CONSTRAINTS for base views (`ZBV_`):**
- A base view selects from exactly **ONE** table function (`ZTF_`).
- A base view **NEVER** joins to another view or table.
- A base view is created **only for raw tables** — never for other calculation
  views. When a HANA data source is another calculation view, reference its
  already-migrated CDS entity directly in a composite or consumption view.
- The final output of a multi-table calculation view is ALWAYS a composite
  (`ZCV_`) or consumption (`ZOV_`) view, **never** a base view.

```abap
@AbapCatalog.sqlViewName: '<SQLVIEWNAME>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '<TABLE> Base - <Description>'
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
        A.<COMPUTED_COLUMN>
}
where A.<FIELD> <= :P_<PARAM>
```

> **Important:** All field names, parameter names, table names, and computed
> column names must be derived from the actual input calculation view.
> The templates in this file use `<PLACEHOLDER>` syntax to show structure;
> never copy placeholder names into generated output.

Note: Parameters in CDS views are also ALL CAPS (e.g., `P_<PARAM_NAME>`).
