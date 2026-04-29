---
description: 'Authoritative ABAP CDS DDL syntax reference for S/4HANA v7.51+. Covers view definitions, types, functions, annotations, parameters, joins, aggregation, and forbidden constructs.'
---

# Instruction: ABAP CDS DDL Syntax Reference (v7.51+)

Use when: generating ABAP CDS DDL targeting S/4HANA from HANA calculation views or functions.

This file is the **authoritative syntax reference** for every CDS view the agent emits.
All code examples below are verified against the SAP NetWeaver 7.51 ABAP CDS specification.

---

## 1. View Definition — Canonical Structure

Every generated CDS view MUST follow this exact skeleton:

```abap
@AbapCatalog.sqlViewName: '<SQL_VIEW_NAME>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '<label up to 60 chars>'
@Metadata.ignorePropagatedAnnotations: true
@Analytics.dataExtraction.enabled: true
define view <CDS_ENTITY_NAME>
  with parameters
    <P_NAME> : <typing>
  as select from <data_source> as <alias>
{
    key <alias>.<FIELD1>,
        <alias>.<FIELD2>,
        <expression> as <ALIAS_NAME>
}
where <conditions>
```

### Rules:
- `@AbapCatalog.sqlViewName` is **mandatory** and comes FIRST. The value is a string
  literal ≤ 16 characters, **uppercase, letters only** (no digits, no underscores,
  no special characters). It represents the underlying database view name.
- `define view` (NOT `define view entity` — that is a newer S/4HANA 2020+ syntax).
- The SELECT list is enclosed in **curly braces** `{ }`.
- Fields are comma-separated. The **last field has NO trailing comma**.
- `key` marks key fields; it appears before `<alias>.<FIELD>`.
- The statement ends with NO semicolon in the `where` clause — the entire DDL
  statement terminates after the last clause.
- Use `as` for alias names on fields. `AS` is also accepted (case-insensitive keywords).
- CDS field identifiers must start with a letter (`A-Z`) and then use only
  letters, digits, and underscores. Identifiers that start with `_` or contain
  `/` are invalid in ABAP CDS and MUST be exposed via a CDS-safe alias.

---

## 2. ABAP Dictionary Types for Parameters and CAST

ABAP CDS uses `abap.<type>` for built-in types. **Never use HANA types** like
`NVARCHAR`, `INTEGER`, `DATE`, `SMALLINT` etc.

| HANA Type              | ABAP CDS Type            | Notes                                |
|------------------------|--------------------------|--------------------------------------|
| `NVARCHAR(n)`          | `abap.char(n)`           | Or `abap.sstring(n)` for longer text |
| `VARCHAR(n)`           | `abap.char(n)`           |                                      |
| `INTEGER`              | `abap.int4`              |                                      |
| `SMALLINT`             | `abap.int2`              |                                      |
| `BIGINT`               | `abap.int8`              |                                      |
| `DECIMAL(p,s)`         | `abap.dec(p,s)`          |                                      |
| `DATE`                 | `abap.dats`              | Fixed 8-char YYYYMMDD                |
| `TIME`                 | `abap.tims`              | Fixed 6-char HHMMSS                  |
| `NVARCHAR(3)` (client) | `abap.clnt`              | Client field                         |
| Currency key (5)       | `abap.cuky(5)`           |                                      |
| Unit key (3)           | `abap.unit(3)`           |                                      |
| Currency amount        | `abap.curr(p,s)`         | Pair with `@Semantics.amount`        |
| Quantity               | `abap.quan(p,s)`         | Pair with `@Semantics.quantity`      |
| `NVARCHAR(n)` (numc)   | `abap.numc(n)`           | When field holds numeric-only chars  |

### Important:
- When a HANA parameter uses `$$<PARAM>$$` and compares to string columns
  in `YYYYMMDD` format, type the CDS parameter as `abap.dats` (preferred) or
  `abap.char(8)` — never `NVARCHAR` or `DATE`.
- Use `cast(x as abap.dats)` when converting a char-8 field to date type.

---

## 3. Parameters — Declaration and Consumption

### 3.1 Declaring Parameters

```abap
define view ZBV_<SYNONYM>
  with parameters
    P_<PARAM_NAME> : abap.dats
  as select from ZTF_<SYNONYM> as A
{ ... }
```

- Parameter names follow `P_<NAME>` convention, UPPER CASE.
- Each parameter is typed with `abap.<type>`.
- Referenced in WHERE/expressions with colon prefix: `:P_<PARAM_NAME>`.

### 3.2 Passing Parameters Between CDS Views

When view A consumes parameterized view B, use the **`$parameters`** syntax:

```abap
define view ZOV_<MEANINGFULNAME>
  with parameters
    P_<PARAM_NAME> : abap.dats
  as select from ZBV_<SYNONYM>
    ( P_<PARAM_NAME> : $parameters.P_<PARAM_NAME> ) as A
    left outer join ZCV_<COMPOSITE> as B
      on A.<JOIN_KEY> = B.<JOIN_KEY>
{ ... }
```

**CRITICAL**: Inside CDS DDL, use colon `:` (not `=`) to bind parameters.
The `=` sign is ONLY used in Open SQL (ABAP SELECT statements), never in CDS DDL.

**CRITICAL**: In WHERE clauses, parameters (`:P_NAME`) can only appear on the
**right side** of a comparison. `A.FIELD = :P_NAME` is valid.
`:P_NAME = ''` is **NOT valid** CDS syntax. Never place a parameter reference
on the left side of a comparison operator.

### 3.3 Parameter Propagation Rule

Every parameter used in a base view MUST be:
1. Declared with `with parameters` on the base view.
2. Re-declared on every consuming (composite/output) view that needs it.
3. Passed via `$parameters.P_NAME` in the `select from` clause.

---

## 4. Joins

```abap
  as select from <source1> as A
    left outer join <source2> as B on A.FIELD1 = B.FIELD1
                                  and A.FIELD2 = B.FIELD2
    inner join <source3> as C      on B.FIELD3 = C.FIELD3
```

| HANA joinType   | CDS DDL              |
|-----------------|----------------------|
| `leftOuter`     | `left outer join`    |
| `inner`         | `inner join` or `join` |
| `rightOuter`    | `right outer join`   |
| `cross`         | `cross join`         |

- Join conditions use `on` (lowercase) followed by field comparisons.
- Multiple join keys are combined with `and`.
- The joined source can itself be a parameterized view call.

---

## 5. Built-In SQL Functions (Available in ABAP CDS 7.51)

### 5.1 String Functions

| Function                            | Description                                |
|-------------------------------------|--------------------------------------------|
| `substring(arg, pos, len)`          | Extract substring (pos is **1-based**)     |
| `concat(arg1, arg2)`               | Concatenate two strings                    |
| `concat_with_space(arg1, arg2, n)`  | Concatenate with n spaces                  |
| `length(arg)`                       | String length                              |
| `left(arg, len)`                    | Left n characters                          |
| `right(arg, len)`                   | Right n characters                         |
| `upper(arg)`                        | Uppercase                                  |
| `lower(arg)`                        | Lowercase                                  |
| `ltrim(arg, char)`                  | Trim leading char                          |
| `rtrim(arg, char)`                  | Trim trailing char                         |
| `lpad(arg, len, src)`              | Left-pad with src to length len            |
| `rpad(arg, len, src)`              | Right-pad with src to length len           |
| `replace(arg1, arg2, arg3)`        | Replace arg2 with arg3 in arg1             |
| `instr(arg, sub)`                  | Position of sub in arg                     |

### 5.2 Numeric Functions

| Function                 | Description                         |
|--------------------------|-------------------------------------|
| `abs(arg)`               | Absolute value                      |
| `ceil(arg)`              | Round up                            |
| `floor(arg)`             | Round down                          |
| `round(arg, pos)`        | Round to pos decimal places         |
| `div(arg1, arg2)`        | Integer division                    |
| `mod(arg1, arg2)`        | Modulo                              |
| `division(arg1, arg2, dec)` | Division with dec decimal places. Use instead of `/` for non-float types. See §5.2.1. |

#### 5.2.1 Division, DEC Limits, and FX Ratio Arithmetic

- **`/` operator forbidden** on `abap.curr`, `abap.dec`, `abap.int` — causes
  "Division x/y is only allowed for float numbers". Always use `division()`.
- **`abap.fltp` forbidden** — cannot be cast to `curr` or `dec`
  ("CAST of type FLTP to type CURR/DEC is not possible").
- **DEC limit is 31**: for `dec(p1,s1) × dec(p2,s2)`, the intermediate
  precision is `p1 + p2`, which MUST be ≤ 31.
- **FX ratio pattern** (validated):
  ```abap
  cast( cast(A.AMOUNT as abap.dec(22,2))
      * cast(division(B.KSL, B.WSL, 8) as abap.dec(9,8))
    as abap.curr(23,2) )
  ```
  `dec(22,2) × dec(9,8)` → DEC(31,10) — exactly at the limit.

### 5.3 Date Functions (CRITICAL — these exist in ABAP CDS)

| Function                                    | Description                            |
|---------------------------------------------|----------------------------------------|
| `dats_is_valid(date)`                       | Returns 1 if valid DATS, else 0        |
| `dats_days_between(date1, date2)`           | Days between two DATS values           |
| `dats_add_days(date, days, on_error)`       | Add days to a DATS value               |
| `dats_add_months(date, months, on_error)`   | Add months to a DATS value             |

- `on_error` accepts: `'FAIL'`, `'NULL'`, `'INITIAL'`, `'UNCHANGED'`.
- Arguments MUST be of type `DATS`. Use `cast(x as abap.dats)` if needed.
- `$session.system_date` gives current date (like `CURRENT_DATE` in HANA).

### 5.4 Currency & Unit Conversion (Built-In Special Functions)

ABAP CDS **does** have `currency_conversion()` built-in. Use named parameters with `=>`:

```abap
currency_conversion(
  amount             => A.WSL,
  source_currency    => A.RWCUR,
  target_currency    => cast( 'USD' as abap.cuky(5) ),
  exchange_rate_type => 'M',
  exchange_rate_date => cast( A.BUDAT as abap.dats ),
  client             => A.MANDT,
  error_handling     => 'KEEP_UNCONVERTED'
) as converted_amount
```

- `exchange_rate_date` (NOT `conversion_date`) — correct parameter name.
- `client` must be passed explicitly using the MANDT field from the source table. The source view/TF must expose MANDT for this to work.
- `target_currency` for a literal value must be cast: `cast( 'USD' as abap.cuky(5) )`.
- This uses TCURR/TCURV tables automatically on the database.
- For ERP-specific conversion with prefactors, decimal shift, etc., the built-in
  function handles `decimal_shift` and `decimal_shift_back` parameters.
- **Schema limitation:** `currency_conversion()` reads ONLY from the current
  client's standard `TCURR`/`TCURV`/`TCURF`/`TCURN`/`TCURX` tables. There is
  NO parameter to redirect it to another schema (e.g. `SAPX40_R.TCURR_X40`).
  When the HANA view's conversion uses custom lookup tables or a non-standard
  schema, the CDS built-in may produce different results. Emit a
  `CURRENCY_CONVERSION` warning and recommend manual validation.

### 5.4.1 Standalone `decimal_shift()` and the Two-Layer Aggregation Pattern

Use `decimal_shift()` when the source amounts are stored in HANA internal format
(no decimal shift applied) and the consumer needs display-ready values.

**Key rules:**
- `decimal_shift()` returns `abap.dec(31,14)` — always wrap in `cast(… as abap.curr(23,2))`.
- `currency_conversion()` also operates on raw (unshifted) amounts — its result
  is already display-ready, so do NOT apply `decimal_shift()` to converted amounts.
- Both functions MUST be applied AFTER aggregation, never before.

**Two-layer pattern** (required when the calc view has both aggregation and
decimal shift / currency conversion):

| Layer | View | Content |
|-------|------|---------|
| Inner | `ZCV_` (composite) | JOIN + WHERE + `GROUP BY` + `sum(A.AMOUNT) as AMOUNT_RAW` on **raw** amounts |
| Outer | `ZOV_` (consumption) | `decimal_shift(A.AMOUNT_RAW, ...)` and `currency_conversion(A.AMOUNT_RAW, ...)` on pre-summed values |

```abap
-- Inner ZCV: aggregates raw amounts
sum(A.AMOUNT) as AMOUNT_RAW
...
group by A.KEY1, A.KEY2, A.CURRENCY, ...

-- Outer ZOV: transforms pre-summed raw amounts
@DefaultAggregation: #SUM
@Semantics.amount.currencyCode: 'DOCUMENT_CURRENCY'
cast( decimal_shift( amount         => A.AMOUNT_RAW,
                     currency       => A.CURRENCY,
                     error_handling => 'KEEP_UNCONVERTED' )
      as abap.curr(23,2) )                             as DOCUMENT_AMOUNT
```

Shifting or converting BEFORE summing distorts results because the shift factor
varies by currency. Aggregating raw values first, then shifting the sum, is
mathematically equivalent to shifting each row then summing — but avoids
precision loss from intermediate rounding.

### 5.5 CAST

```abap
cast(a.field as abap.char(8))
cast(a.field as abap.dats)
cast(a.amount as abap.dec(23,2))
cast('literal' as abap.cuky(5))
```

### 5.6 CASE Expressions

**RESTRICTION:** In a searched `CASE WHEN` clause, conditions must use
comparison operators (`=`, `<>`, `<`, `>`, `<=`, `>=`, `LIKE`, `BETWEEN`,
`IS NULL`, `IS NOT NULL`). **Function calls are NOT allowed as operands
in CASE WHEN conditions.** For example, `when instr(A.FIELD, 'x') > 0`
will fail with "Functions are not supported as operators in the SEARCHED
CASE WHEN clause".

**Containment check pattern (`> 0` only):** When the HANA source uses
`INSTR(field, 'x') > 0` or `LOCATE(field, 'x') > 0` inside a CASE WHEN
(i.e., "does the field contain this character?"), replace with `LIKE`:

```abap
-- WRONG: function call in CASE WHEN condition
case when instr(A.ZWELS, '$') > 0 then 'Y' else 'N' end

-- CORRECT: use LIKE pattern instead
case when A.ZWELS like '%$%' then 'Y' else 'N' end
```

**Positional checks (`> 1`, `= N`, etc.):** When the HANA source compares
`INSTR`/`LOCATE` to a value other than 0 (e.g., `INSTR(field, 'x') > 1`
meaning "x appears at position 2 or later"), a simple `LIKE` is NOT
equivalent. These positional checks MUST be computed in the AMDP
(`emit_in_amdp`) since CDS has no position-returning string function
that can be used inside `CASE WHEN`.

**Function calls in CASE WHEN conditions (any function: `RIGHT`, `LEFT`, `SUBSTRING`, `REPLACE`, etc.):**
ABAP CDS does NOT allow any function call as the left-hand expression of a
searched CASE `WHEN` condition. This restriction applies universally — not just
to string functions. Any `case when func(...) = value` construct is rejected.

When the logic is purely equality-based (every branch checks equality), rewrite
to a **simple CASE** that places the function call on the outer `case` expression:

```abap
-- WRONG for ANY function: searched CASE with function in WHEN condition
case
  when some_function( A.FIELD1, arg ) = A.FIELD2 then 'Y'
  else 'N'
end

-- CORRECT: simple CASE — function goes on the case expression, values on WHEN
case some_function( A.FIELD1, arg )
  when A.FIELD2 then 'Y'
  else 'N'
end
```

This rewrite is valid when all branches are strict equality comparisons. If
branches involve inequality (`>`, `<`, `BETWEEN`) or multiple conditions, the
logic must be restructured (e.g., pre-compute in AMDP via `emit_in_amdp`).

Simple CASE (value match):

```abap
case a.field
  when 'A' then 'Active'
  when 'I' then 'Inactive'
  else 'Unknown'
end as status_text
```

Searched CASE (condition-based):

```abap
case
  when a.amount > 0 then 'Positive'
  when a.amount < 0 then 'Negative'
  else 'Zero'
end as amount_sign
```

### 5.7 Aggregate Functions

| Function          | Usage                           |
|-------------------|---------------------------------|
| `sum(arg)`        | Sum (numeric only)              |
| `min(arg)`        | Minimum value                   |
| `max(arg)`        | Maximum value                   |
| `avg(arg)`        | Average (returns FLTP)          |
| `count(*)`        | Row count                       |
| `count(distinct x)` | Distinct value count         |

- Aggregate fields MUST have an alias: `sum(A.WSL) as WSL`.
- All non-aggregated fields MUST appear in `group by`.

### 5.8 Coalesce

```abap
coalesce(A.FIELD, 'default_value') as FIELD
```

### 5.9 Parent-Child Hierarchy Views (`define hierarchy`)

Use on **S/4HANA 2020+ (ABAP 7.54+)**. Replaces HANA `inlineHierarchy` definitions
and procedural tree-traversal functions.

**Structural constraint:** The hierarchy source MUST be a `define view` with a
self-association. A `define table function` cannot expose associations and therefore
cannot be used as a hierarchy source directly — always place a thin base view
between the TF and the hierarchy:

```
ZTF_<TABLE>  →  ZBV_<TABLE> (with _parent self-assoc)  →  ZH_<NAME>  →  ZOV_<NAME>
```

**Base view with `_parent` self-association:**
```abap
define view ZBV_<TABLE>
  as select from ZTF_<TABLE> as A
  association [0..1] to ZBV_<TABLE> as _parent
    on _parent.NODEID = A.PARENTID
{
    key A.NODEID,
        A.PARENTID,
        ...,
        _parent
}
```

**Hierarchy view:**
```abap
define hierarchy ZH_<NAME>
  as parent child hierarchy(
    source ZBV_<TABLE>
    child to parent association _parent
    start where PARENTID = '00000000'
    siblings order by NODEID
    orphans root
  )
{
    key NODEID,
        PARENTID,
        ...,
        $node.hierarchy_level as HIERARCHY_LEVEL,
        $node.hierarchy_rank  as HIERARCHY_RANK
}
```

**Key built-in node attributes:**

| Attribute | Description |
|-----------|-------------|
| `$node.hierarchy_rank` | Depth-first sequence number (1-based, includes root) |
| `$node.hierarchy_level` | Depth in tree (root = 1) |
| `$node.parent_id` | Parent node identifier |
| `$node.node_id` | Current node identifier |
| `$node.hierarchy_is_orphan` | True if node has no valid parent |

**To zero-pad `hierarchy_rank` to match HANA sequential IDs:**
```abap
lpad(cast(A.HIERARCHY_RANK - 1 as abap.char(20)), 4, '0') as HIER_ID
```
Use `abap.char(20)` (not 4) for the cast — the compiler checks the theoretical
max of the source integer type, not the actual value range.

**Filtering the root node:** Apply `where HIERARCHY_LEVEL > 1` in the view
immediately after the hierarchy (a second `ZBV_` reading from `ZH_`), not in
the hierarchy definition itself — `start where` defines the root condition and
the root row must exist in the source data.

---

## 6. HANA-to-CDS Function Mapping Table

This is the authoritative mapping. The agent MUST consult this table for every
formula extracted from an `.hdbcalculationview`.

| HANA Function                | CDS Equivalent                                    | Classification     |
|------------------------------|---------------------------------------------------|--------------------|
| `midstr(s, pos, len)`        | `substring(s, pos, len)`                          | `emit_cds_expr`    |
| `SUBSTRING(s, pos, len)`     | `substring(s, pos, len)`                          | `emit_cds_expr`    |
| `CONCAT(a, b)`               | `concat(a, b)`                                    | `emit_cds_expr`    |
| `LENGTH(s)`                  | `length(s)`                                       | `emit_cds_expr`    |
| `UPPER(s)`                   | `upper(s)`                                        | `emit_cds_expr`    |
| `LOWER(s)`                   | `lower(s)`                                        | `emit_cds_expr`    |
| `REPLACE(s, old, new)`       | `replace(s, old, new)`                            | `emit_cds_expr`    |
| `LPAD(s, len, pad)`          | `lpad(s, len, pad)`                               | `emit_cds_expr`    |
| `LTRIM(s, c)` / `RTRIM`      | `ltrim(s, c)` / `rtrim(s, c)`                     | `emit_cds_expr`    |
| `LEFT(s, n)` / `RIGHT`       | `left(s, n)` / `right(s, n)`                      | `emit_cds_expr`    |
| `ABS(x)`                     | `abs(x)`                                          | `emit_cds_expr`    |
| `ROUND(x, p)`                | `round(x, p)`                                     | `emit_cds_expr`    |
| `CEIL(x)` / `FLOOR(x)`       | `ceil(x)` / `floor(x)`                            | `emit_cds_expr`    |
| `COALESCE(a, b)`              | `coalesce(a, b)`                                   | `emit_cds_expr`    |
| `CASE ... END`                | `case ... end`                                     | `emit_cds_expr`    |
| `TO_NVARCHAR(x, fmt)`        | `cast(x as abap.char(n))` — no format support     | `emit_with_review` |
| `TO_DATE(x)`                 | `cast(x as abap.dats)`                             | `emit_with_review` |
| `ADD_DAYS(date, n)`          | `dats_add_days(date, n, 'INITIAL')`                | `emit_cds_expr` *  |
| `DAYS_BETWEEN(d1, d2)`       | `dats_days_between(d1, d2)`                        | `emit_cds_expr`    |
| `ADD_MONTHS(date, n)`        | `dats_add_months(date, n, 'INITIAL')`              | `emit_cds_expr`    |
| `DAYNAME(date)`              | — not in CDS; compute in **AMDP**                 | `emit_in_amdp`     |
| `DAYOFYEAR(date)`            | — not in CDS; compute in **AMDP**                 | `emit_in_amdp`     |
| `DAYOFWEEK(date)`            | — not in CDS; compute in **AMDP**                 | `emit_in_amdp`     |
| `WEEKDAY(date)`              | — not in CDS; compute in **AMDP**                 | `emit_in_amdp`     |
| `LAST_DAY(date)`             | — not in CDS; compute in **AMDP**                 | `emit_in_amdp`     |
| `MONTH(date)` / `YEAR(date)` | `substring(cast(d as abap.char(8)),5,2)` etc.      | `emit_with_review` |
| `ROW_NUMBER() OVER (...)`    | — not in CDS; compute in **AMDP**                 | `emit_in_amdp`     |
| `RANK() OVER (...)`          | — not in CDS; compute in **AMDP**                 | `emit_in_amdp`     |
| `LAG()` / `LEAD()`           | — not in CDS; compute in **AMDP**                 | `emit_in_amdp`     |
| `IFNULL(a, b)`               | `coalesce(a, b)`                                   | `emit_cds_expr`    |
| `NULLIF(a, b)`               | `case when a = b then null else a end`             | `emit_cds_expr`    |
| `LOCATE(s, sub)`             | `instr(s, sub)`                                    | `emit_cds_expr`    |
| `INSTR/LOCATE > 0 in CASE`   | `field like '%x%'` (containment only — see § 5.6)  | `emit_cds_expr`    |
| `INSTR/LOCATE > N in CASE`   | Positional check; compute in **AMDP** (see § 5.6)  | `emit_in_amdp`     |
| `IN (a, b, ...)`             | `field = 'a' or field = 'b' or ...`                | `emit_cds_expr`    |

\* `ADD_DAYS` maps to `dats_add_days()` ONLY if the argument is typed as `DATS`.
When the HANA formula operates on `NVARCHAR` date strings, the agent must first
`cast(x as abap.dats)` before calling `dats_add_days()`.

---

## 7. Annotations — Mandatory Set

Every generated view MUST include these annotations in this exact order:

```abap
@AbapCatalog.sqlViewName: '<SQL_VIEW_NAME>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '<descriptive label, max 60 chars>'
@Metadata.ignorePropagatedAnnotations: true
@Analytics.dataExtraction.enabled: true
```

### SQL View Name Algorithm:
1. Derive a concise abbreviation from the CDS entity name.
2. Uppercase, keep only `[A-Z]` (**letters only** — no digits, no underscores).
3. Truncate to **16 characters**.
4. If collision with another view in the same generation, append a short letter
   suffix and re-truncate.
5. Must start with a letter.

Examples:
- `ZBV_ACDOCA_X40` → `ZBVACDOCAX`
- `ZCV_VENDORMASTER` → `ZCVVENDORMASTER`
- `ZOV_SUMMARY` → `ZOVSUMMARY`

> These are illustrative. The agent derives SQL view names from the actual
> CDS entity names generated for each input file.

### Semantic Annotations (add when applicable):
```abap
@Semantics.amount.currencyCode: '<currency_field>'    -- for amount fields
@Semantics.currencyCode: true                          -- for currency key fields
@Semantics.quantity.unitOfMeasure: '<unit_field>'      -- for quantity fields
@Semantics.unitOfMeasure: true                         -- for unit key fields
```

### Analytical Annotations (CUBE views)

When the HANA calc view has `dataCategory="CUBE"` and `outputViewType="Aggregation"`,
the consumption view needs:

```abap
@Analytics.dataCategory: #CUBE                     -- view-level
@DefaultAggregation: #SUM                          -- per measure field
@Semantics.amount.currencyCode: 'CURRENCY'         -- per measure field
```

`@DefaultAggregation` tells BI consumers how to aggregate each measure.
Map from the HANA XML `aggregationType` attribute:

| HANA `aggregationType` | CDS annotation |
|------------------------|----------------|
| `sum` | `@DefaultAggregation: #SUM` |
| `min` | `@DefaultAggregation: #MIN` |
| `max` | `@DefaultAggregation: #MAX` |
| `count` | `@DefaultAggregation: #SUM` (count is pre-computed) |

---

## 8. View and Table Function Naming Convention

| Layer            | Prefix   | Pattern                       | Purpose                                |
|------------------|----------|-------------------------------|----------------------------------------|
| Table Function   | `ZTF_`   | `ZTF_<SYNONYM>`               | Cross-schema data access wrapper       |
| AMDP Class       | `ZCL_`   | `ZCL_<SYNONYM>`               | Implements the table function          |
| AMDP Method      | `ZMETH_` | `ZMETH_<SYNONYM>`             | Method inside the AMDP class           |
| Base view        | `ZBV_`   | `ZBV_<SYNONYM>`               | 1:1 projection on a table function     |
| Composite view   | `ZCV_`   | `ZCV_<MEANINGFULNAME>`        | Joins of base views                    |
| Consumption view | `ZOV_`   | `ZOV_<MEANINGFULNAME>`        | Final reporting/analytics view         |

- **Every raw table (synonym)** referenced in a calculation view or function MUST get its own
  table function (`ZTF_`) and AMDP class (`ZCL_`). Table function names use the
  **original synonym name** from the calculation view (ALL CAPS, including suffix
  like `_X40`).
- **Every raw table** also gets a base view (`ZBV_`) that `select from` the table
  function — NOT the raw table.
- **NEVER** create a `ZTF_`, `ZCL_`, or `ZBV_` for data sources that are other
  calculation views. Reference the already-migrated CDS entity (`ZBV_`, `ZCV_`,
  or `ZOV_`) directly in composite or consumption views.
- **All joins** between tables happen in composite (`ZCV_`) or consumption (`ZOV_`)
  views using CDS JOIN syntax — **never** in AMDP classes.
- The **final output** of a multi-table calculation view is ALWAYS a `ZCV_` or
  `ZOV_` view, **never** a `ZBV_`.
- Composite and consumption views use meaningful, descriptive names in ALL CAPS.
- CDS entity names: **ALL CAPS**, up to 30 characters.
- SQL view names (`@AbapCatalog.sqlViewName`): **uppercase, letters only**, ≤ 16 characters.
- Table names in documentation and diagrams: always ALL CAPS.

---

## 9. Predicate Transformation: IN → OR

ABAP CDS supports `IN` in `WHERE` clauses, but for maximum compatibility and clarity,
convert `IN (a, b, ...)` to explicit `OR`:

```abap
-- HANA: WHERE "<FIELD>" IN ('<VAL1>', '<VAL2>')
-- CDS:
where A.<FIELD> = '<VAL1>' or A.<FIELD> = '<VAL2>'
```

---

## 10. Interval/Range Parameters

When the source HANA variable has `selection/@type = 'Interval'` or `'Range'`:

```abap
define view ZBV_<SYNONYM>
  with parameters
    P_<FIELD>_LOW  : abap.char(10),
    P_<FIELD>_HIGH : abap.char(10)
  as select from ZTF_<SYNONYM> as A
{
    key A.<KEY_FIELD1>,
    key A.<KEY_FIELD2>,
        A.<FIELD1>
}
where A.<FIELD> >= :P_<FIELD>_LOW
  and A.<FIELD> <= :P_<FIELD>_HIGH
```

**IMPORTANT**: Do NOT use `:P_PARAM = ''` guard patterns. CDS DDL does not allow
parameters on the left side of comparisons. Use direct field comparisons only:
`A.FIELD = :P_PARAM`, `A.FIELD >= :P_LOW`, etc.

---

## 11. Aggregation Views

```abap
@AbapCatalog.sqlViewName: '<SQLNAME>'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '<description>'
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

**GROUP BY rule**: EVERY non-aggregated field in the SELECT list MUST appear in GROUP BY.
The agent must verify this after generating each aggregation view.

---

## 12. Associations (Alternative to Joins)

ABAP CDS supports associations for navigation:

```abap
define view ZBV_<SYNONYM>
  as select from ZTF_<SYNONYM> as A
    association [0..1] to <lookup_view> as _LookupText
      on _LookupText.<FIELD> = A.<FIELD>
     and _LookupText.<LANG_FIELD> = 'E'
{
    key A.<KEY_FIELD1>,
    key A.<KEY_FIELD2>,
        _LookupText.<TEXT_FIELD>,
        _LookupText  -- expose the association
}
```

Use associations when the join is optional/navigational. Use explicit JOINs when
the join affects filtering or aggregation.

---

## 13. Constructs NOT Available in ABAP CDS Views

These HANA constructs cannot be expressed in a `define view`. However, many
can be computed in the **AMDP SQLScript** layer (table function). See
`.github/instructions/table-functions.instructions.md` for the `emit_in_amdp`
classification.

### Functions in WHERE Clauses (FORBIDDEN)

ABAP CDS does **not** allow function calls as operands in WHERE conditions.
This is the most common activation error when translating calc view filters.

```abap
-- WRONG — will not activate:
where substring(A.LQPOS, 13, 1) >= '3'
where left(A.KUNNR, 2) = 'BP'

-- CORRECT — pre-compute in base view, filter on alias:
-- In ZBV: substring(A.LQPOS, 13, 1) as LQPOS_LEVEL
-- In ZCV: where A.LQPOS_LEVEL >= '3'

-- CORRECT — use LIKE pattern:
where A.LQPOS like '____________3___'
where A.KUNNR like 'BP%'
```

**Preferred workaround:** Add a computed column in the base view (`ZBV_`) and
filter on the alias in the consuming view. This is cleaner than LIKE patterns
and works for all comparison operators.

See `.github/instructions/common-mistakes.instructions.md` §7 for the full
pattern reference.

### Available in AMDP (`emit_in_amdp`)
These are NOT available in CDS views but ARE available in AMDP SQLScript.
Compute them in the AMDP method and return as table function columns:
- `DAYNAME()`, `DAYOFYEAR()`, `DAYOFWEEK()`, `WEEKDAY()`, `LAST_DAY()`
- Window functions: `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `LAG()`, `LEAD()`
- `ADD_DAYS()` on non-DATS types, `TO_DATE()` with format patterns

### Truly Unsupported (`requires_review`)
These cannot be auto-generated in CDS or AMDP and need architect review:
- Temporary tables, procedural logic, cursors
- Recursive CTEs
- Dynamic SQL
- Complex multi-step procedural transformations

For `emit_in_amdp` items:
1. Add the computed column to the AMDP `RETURN SELECT`.
2. Add the column to the CDS table function `returns { }` block.
3. The base view simply selects the pre-computed column.
4. Emit an `EMIT_IN_AMDP` warning (medium severity).

For `requires_review` items:
1. Add a `-- TODO: requires architect review` comment in the CDS view.
2. Document the original HANA formula in the migration documentation.
3. Emit a `REQUIRES_REVIEW` warning (high severity).

---

## 14. CDS Table Function Syntax

For complete table function DDL syntax, AMDP class templates, client field
rules, computed column placement, and schema derivation, see the dedicated
reference: `.github/instructions/table-functions.instructions.md`.

### Key Differences from `define view`

| Aspect | `define view` | `define table function` |
|--------|--------------|------------------------|
| Keyword | `define view` | `define table function` |
| Field separator | comma (`,`) | semicolon (`;`) |
| Data source | `as select from` | `implemented by method` |
| SQL view name | Required (`@AbapCatalog.sqlViewName`) | NOT used |
| Key fields | `key` keyword allowed | No `key` keyword |
| Last field | No trailing comma | Semicolon after every field |
| Statement end | No semicolon | Semicolon after `implemented by method` |
| Client field | N/A | First field: `MANDT : s_mandt;` or `RCLNT : s_mandt;` |

---

## 15. Safety Rules

- NEVER auto-deploy CDS DDL. All output is static files for manual import to ADT.
- NEVER emit `.env`, credentials, connection strings, or transport scripts.
- ALWAYS include `@AccessControl.authorizationCheck: #NOT_REQUIRED` (or
  `#CHECK` / `#PRIVILEGED_ONLY` if the user specifies a DCL requirement).
- Mark every assumption or HANA-specific construct that could not be translated
  with a `-- TODO:` comment in the DDL and a warning in the migration plan.
