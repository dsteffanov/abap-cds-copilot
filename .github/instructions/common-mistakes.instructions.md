---
description: 'Common pitfalls and corrections discovered during HANA-to-CDS migration. Read this as a pre-flight checklist before generating CDS DDL.'
applyTo: '**/*.cds.ddl,**/*.abap,**/*.hdbcalculationview'
---

# Common Mistakes & Corrections

This file consolidates lessons learned from real migration attempts. Each item
caused an activation failure or data-correctness bug in ADT. The agent MUST
check all items below before emitting CDS output.

---

## 1. Column Naming — TF/AMDP Use DB Names, Not Calc View Aliases

The HANA `<mapping target="ALIAS" source="REAL_COL"/>` creates a logical alias.
**TF/AMDP must always use the `source` (real DB column name).**

| Wrong | Correct | Explanation |
|-------|---------|-------------|
| `FACTORED_KUNNR` in TF | `KUNNR` in TF | `FACTORED_KUNNR` is a calc view alias |
| `LTEXT` in TF | `L_TEXT` in TF | FLQLPOST column has underscore |

Aliasing happens in the CDS view: `A.KUNNR as FACTORED_KUNNR`.

---

## 2. Column Lengths — Match DB Definition, Not Calc View Display Length

Calc view `@length` attributes are display hints. The TF `returns { }` must
match the **actual DB column length**.

| Example | DB Definition | Calc View | TF Must Use |
|---------|--------------|-----------|-------------|
| `FLQLPOST.L_TEXT` | `NVARCHAR(60)` | `length="40"` | `abap.char(60)` |

When in doubt, check the table definition (SE11/SE16) or `.hdbdd` file.

---

## 3. Client Field Names Vary by Table

Not every SAP table uses `MANDT`. The TF first field must match the actual
client column name.

| Client Column | Tables |
|--------------|--------|
| `MANDT` | Most SAP tables (T001, KNA1, KNB1, LFA1, LFB1, T052, etc.) |
| `RCLNT` | ACDOCA, ACDOCP, ACDOCU |
| `CLIENT` | BUT000, other Business Partner tables |

Always verify before generating. Wrong client field → activation error.

---

## 4. Calculated Column Placement — CDS First, AMDP Only When Necessary

Many HANA functions have CDS equivalents. Only use AMDP for functions that
genuinely do not exist in CDS.

| Available in CDS (use in BV/CV/OV) | AMDP Only (`emit_in_amdp`) |
|------------------------------------|----------------------------|
| `CASE`, `LEFT`, `RIGHT`, `SUBSTRING` | `DAYNAME()`, `DAYOFYEAR()` |
| `CONCAT`, `LENGTH`, `REPLACE` | `LAST_DAY()`, `WEEKDAY()` |
| `COALESCE` (= IFNULL), `ABS`, `ROUND` | `ROW_NUMBER()`, `RANK()` |
| `instr()` (= LOCATE), `LIKE` | `LAG()`, `LEAD()` |
| `dats_days_between()` (= DAYS_BETWEEN) | `ADD_DAYS()` on non-DATS types |
| `dats_add_days()`, `$session.system_date` | |

**Common mistake:** Putting `CASE` or `LOCATE→instr()` in AMDP when they
belong in CDS.

---

## 5. Key Fields — ALL Keys Must Be Included

Every key field of the source table MUST appear in the TF/AMDP/BV, even if
the calc view only uses a subset. Missing key fields cause incorrect joins
and unexpected aggregation.

---

## 6. Dedup Aggregation Nodes — GROUP BY Required

A `Calculation:AggregationView` with **no measures** (only attributes) is a
**dedup node** — it performs implicit `SELECT DISTINCT`.

**Detection:**
1. Node type is `Calculation:AggregationView`
2. No `viewAttribute` has `aggregationType` set
3. No `<baseMeasures>` or `<calculatedMeasures>`

**Translation:** The CDS view MUST include `GROUP BY` on all SELECT fields.
Without this, downstream joins fan out and produce incorrect row counts.

**Also applies at scenario level:** If the `<Calculation:scenario>` element has
`outputViewType="Aggregation"` + `dataCategory="DIMENSION"`, the final `ZOV_`
must include `GROUP BY` on all fields.

**Example:** `ZFI_AR_FACT` `Aggregation_1` in CF_CustomerInfo deduplicates
factoring rows to `(KUNNR, BUKRS)` before the left outer join.

---

## 7. WHERE Clause — Functions Not Allowed as Predicates

ABAP CDS does **not** allow function calls as operands in WHERE conditions.
Functions are valid in `{ }` SELECT expressions and `CASE` expressions, but
not in `WHERE`.

| Fails | Works | Strategy |
|-------|-------|----------|
| `where substring(A.X, 13, 1) = '3'` | `where A.X_LEVEL = '3'` | Pre-compute in base view |
| `where substring(A.X, 13, 1) >= '3'` | `where A.X like '____________3___'` | Use LIKE pattern |
| `where left(A.X, 2) = 'BP'` | `where A.X like 'BP%'` | Use LIKE pattern |

**Preferred approach:** Add a computed column in the base view (`ZBV_`) and
filter on the alias in the consuming composite/consumption view. This is
cleaner than LIKE patterns and works for `<>`, `>=`, `IN` equivalents.

---

## 8. Activation Order — TF Before AMDP

The AMDP class contains `FOR TABLE FUNCTION ZTF_...` which creates a
compile-time dependency. Always activate in this order:

```
TF → AMDP → BV → CV → OV
```

Mass-activating TF + AMDP together may fail if the system resolves
dependencies in alphabetical order (ZCL_ before ZTF_).

---

## 9. Parameter Position in WHERE — Right Side Only

CDS parameters (`:P_NAME`) can only appear on the **right side** of a
comparison operator.

| Wrong | Correct |
|-------|---------|
| `:P_NAME = ''` | `A.FIELD = :P_NAME` |
| `:P_START <= A.DATE` | `A.DATE >= :P_START` |

---

## 10. CASE WHEN — No Function Calls in Conditions

In CDS, `CASE WHEN <condition>` does not support function calls as operands.

| Wrong | Correct |
|-------|---------|
| `when instr(A.X, 'BP') > 0` | `when A.X like '%BP%'` |
| `when left(A.X, 2) = 'BP'` | Use simple CASE: `case left(A.X, 2) when 'BP' then ...` |

For containment checks, use `LIKE`. For equality checks on function results,
rewrite as a **simple CASE** with the function on the `case` expression.

---

## 11. Division — Use `division()`, Never `/`

The `/` operator on `abap.curr`, `abap.dec`, `abap.int` causes activation
errors or silent precision loss.

```abap
-- Wrong:
A.AMOUNT / B.TOTAL

-- Correct:
division(A.AMOUNT, B.TOTAL, 8)
```

When multiplying mixed-precision decimals, ensure the result stays within
DEC(31) limit: `dec(22,2) × dec(9,8)` → `DEC(31,10)` is exactly at limit.

---

## 12. SQL View Name Constraints

`@AbapCatalog.sqlViewName` must be:
- ≤ 16 characters
- Uppercase **letters only** (A–Z)
- No digits, underscores, or special characters
- Unique across the entire project

| Wrong | Why | Fix |
|-------|-----|-----|
| `ZBV_ACDOCA_X40` | Contains underscore + digit | `ZBVACDOCAX` |
| `ZOVCFCVPAYMTR123` | >16 chars + digit | `ZOVCFCVPAYMTR` |

---

## 13. CASE WHEN — `cast()` Not Allowed as WHEN Operand in Simple CASE

In a **simple CASE** (`case X when Y`), the WHEN operand must be a plain
literal or column identifier. A `cast()` call is forbidden.

| Wrong | Correct |
|-------|---------|
| `case T.AMT when cast(0 as abap.curr(13,2))` | `case when T.AMT = 0` |

**Fix:** Convert to a **searched CASE** (`case when X = literal`). Comparing
currency/decimal fields to the integer literal `0` is always valid.

---

## 14. `division()` — Precision Argument Maximum Is 6

The third argument of `division(a, b, n)` must be ≤ 6. Any higher value
causes an activation error.

| Wrong | Correct |
|-------|---------|
| `division(A, B, 10)` | `division(A, B, 6)` |

Result type for `division(..., 6)` should be `abap.dec(16,6)` (16 total
digits, 6 decimal places). Use this consistently for ratio columns.

---

## 15. FLTP Literals — `cast(x.y as abap.dec(...))` Always Fails

Any decimal literal (e.g. `1.0`, `0.0`, `0.00`) is treated as FLTP (float)
by the CDS compiler. Casting FLTP to DEC/CURR is forbidden.

| Wrong | Correct |
|-------|---------|
| `cast( 1.0 as abap.dec(16,6) )` | `cast( 1 as abap.dec(16,6) )` |
| `cast( 0.0 as abap.dec(16,6) )` | `cast( 0 as abap.dec(16,6) )` |
| `cast( 0.00 as abap.dec(13,2) )` | `cast( 0 as abap.dec(13,2) )` |
| `cast( 0.00 as abap.curr(13,2) )` | `cast( 0 as abap.curr(13,2) )` |

**Rule:** Always use integer literals inside `cast()` targeting `abap.dec`,
`abap.curr`, or `abap.cuky`.

---

## 16. `cast(n as abap.dec(p,s))` — Integer Part Must Fit

`abap.dec(p,s)` has `p-s` integer digits. If `p = s` (e.g. `dec(10,10)`),
the integer part is **zero digits** — casting any non-zero literal overflows.

| Wrong | Why | Fix |
|-------|-----|-----|
| `cast( 1 as abap.dec(10,10) )` | 0 integer digits — overflow | `cast( 1 as abap.dec(16,6) )` |
| `cast( 1 as abap.dec(6,6) )` | 0 integer digits — overflow | `cast( 1 as abap.dec(7,6) )` |

For ratio results from `division(..., 6)`, use `abap.dec(16,6)` throughout.

---

## 17. `abap.int1` Is Unsigned (TinyInt) — Cannot Store Negative Values

`abap.int1` maps to HANA `TINYINT` (0–255). Negative integer literals
(`-1`, `-2`, etc.) overflow at runtime with "numeric overflow: convert to
TinyInt".

| Wrong | Correct |
|-------|---------|
| `cast( -1 as abap.int1 )` | `cast( -1 as abap.int2 )` |

`abap.int2` maps to HANA `SMALLINT` (−32768..32767) and is the correct type
for sign-flag columns that use values −1 and +1.

---

## 18. `sum(1)` Overflows with >255 Rows (TinyInt Inference)

The CDS compiler infers an untyped integer literal `1` inside `sum()` as
`INT1` (TinyInt, max 255). When the document has more than 255 line items,
HANA raises "numeric overflow: convert from N to TinyInt".

**Fix:** Pre-compute `cast( 1 as abap.int4 ) as ITEM_ONE` in the base view
(`ZBV_`), then use `sum( A.ITEM_ONE )` in the aggregation view. The `INT4`
type propagates correctly through `sum()`.

| Wrong | Correct |
|-------|---------|
| `sum( 1 ) as CC_TOTAL_ITEM_COUNT` | Pre-compute `ITEM_ONE` in ZBV, then `sum( A.ITEM_ONE )` |

---

## 19. Complex Expressions Inside `division()` Arguments Are Forbidden

`division(a, b, n)` only accepts identifiers, literals, parameters, and
`cast()` of identifiers at positions 1 and 2. Nested `case`, `abs()`,
or any other function call causes "only Expressions, Literals, Columns,
Paths, Parameters allowed".

| Wrong | Correct |
|-------|---------|
| `division( case A.AUGST when '9' then abs(A.AUGBT) else 0 end, B.TOTAL, 6 )` | Pre-compute as `CC_ABS_CLEARED_AMT` in BV or AGG; then `division( cast( A.CC_ABS_CLEARED_AMT as abap.dec(22,2) ), cast( B.TOTAL as abap.dec(22,2) ), 6 )` |

**Rule:** Any non-trivial numerator or denominator must be pre-computed as a
named column in a lower-layer view, then referenced by identifier in `division()`.

---

## 20. Aggregation Nodes — ALL Non-Measure Fields Need GROUP BY

A calc-view Aggregation node that groups dimension attributes is **not** a
simple projection. Even if the original node appears to "just select" fields,
if the source table can have multiple rows with the same key, a `GROUP BY` is
required. Missing `GROUP BY` causes fan-out (duplicate rows) in downstream
joins.

**Detection:** If any calc-view node has `aggregationType` attributes on
measures, the CDS translation needs `sum()/min()/max()` on those measures
**plus** `GROUP BY` on all non-measure fields.

---

## 21. `cast()` in CASE WHEN Conditions — Use Literal `0` Instead

Comparing a column to `cast(0 as abap.curr(13,2))` inside a `CASE WHEN`
condition produces "Random expressions are not supported in a condition".

| Wrong | Correct |
|-------|---------|
| `when A.AMT <> cast( 0 as abap.curr(13,2) )` | `when A.AMT <> 0` |
| `when A.AMT < cast( 0 as abap.curr(13,2) )` | `when A.AMT < 0` |

Comparing `abap.curr` or `abap.dec` fields directly to the integer literal
`0` is always valid in CDS `CASE WHEN` conditions.

---

## 22. `division()` — Zero Guard Required When View Feeds BW Open ODS View

The CDS `division(a, b, n)` function is documented as zero-safe (returns 0
when `b = 0`), **but only when executed through the ABAP Open SQL runtime**.

When the same view is consumed via a BW Open ODS View / Composite Provider,
HANA's AttributeEngine evaluates the underlying SQL `ROUND(a/b, n)`
directly with no zero protection. Any row with `b = 0` triggers:

```
SQL code 304: division by zero undefined: search table error: [6859]
AttributeEngine: divide by zero
```

ADT Open SQL on the same view returns no error — the failure only appears
in AfO / BW reporting.

**Rule.** Any CDS view annotated with `@Analytics.dataExtraction.enabled:
true`, `@Analytics.dataCategory`, or consumed by a BW Open ODS View MUST
wrap every `division()` whose denominator can be zero in an explicit
`CASE WHEN` guard:

```cds
-- Wrong (works in ADT, fails in BW AfO):
cast( division( cast(A.NUMER as abap.dec(22,2)),
                cast(A.DENOM as abap.dec(23,2)),
                2 )
      as abap.dec(9,2) ) as RATIO

-- Correct:
cast( case when A.DENOM = 0
           then cast( 0 as abap.dec(23,2) )
           else division( cast(A.NUMER as abap.dec(22,2)),
                          cast(A.DENOM as abap.dec(23,2)),
                          2 )
      end
      as abap.dec(9,2) ) as RATIO
```

Add the guard once per `division()` call, even when the denominator is the
same field repeatedly (HANA evaluates each occurrence independently).
