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
