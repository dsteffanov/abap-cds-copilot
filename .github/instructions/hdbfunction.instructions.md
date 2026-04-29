---
description: 'Rules for parsing SAP HANA .hdbfunction files. Covers function signature extraction, parameter mapping, and integration with calculation view translation.'
applyTo: '**/*.hdbfunction'
---

# Instruction: Parsing `.hdbfunction` Files

Use when: the user provides `.hdbfunction` artifacts or references HANA functions
consumed by a calculation view.

---

## 1. Purpose

Parse HANA SQLScript functions to determine:
1. Whether the logic can be inlined as CDS expressions.
2. Whether the logic requires architect review (too complex for CDS).
3. Whether manual reimplementation is required.

---

## 2. Parsing Steps

### 2.1 Extract Function Signature

From the `FUNCTION` declaration:
- **Name**: the function identifier (e.g., `CA_TF_D_FI_CFIN_RECON_X40`)
- **Parameters**: input parameters with name, type, and direction
- **Return type**: `RETURNS TABLE (...)` for table functions or a scalar type
- **Language**: `LANGUAGE SQLSCRIPT` confirms SQLScript implementation
- **Security**: `SQL SECURITY INVOKER` or `DEFINER`

Apply the same source-name resolution as for calculation views:
if the function name contains `_X[0-9A-Z]+`, strip the suffix to derive
`resolvedName` (e.g., `CA_TF_D_FI_CFIN_RECON`).

### 2.2 Analyze Function Body

Scan the body for constructs and classify:

| Construct Found                              | Classification       |
|----------------------------------------------|----------------------|
| Simple SELECT with WHERE, no window funcs    | `table_simple`       |
| `ROW_NUMBER() OVER (...)`                    | `table_window`       |
| `RANK()`, `DENSE_RANK()`, `LAG()`, `LEAD()` | `table_window`       |
| Temporary tables, variables, loops           | `procedural`         |
| DML (INSERT, UPDATE, DELETE)                 | `side_effecting`     |
| External HTTP calls, `SQLSCRIPT_SYNC`        | `side_effecting`     |
| Pure scalar expression                       | `scalar_simple`      |
| CE functions (`CE_JOIN`, `CE_CALC`, etc.)    | `ce_function`        |

### 2.3 Map Referenced Tables

Extract all table names from the function body (e.g., `FROM CFIN_AIF_IDX_TBL`).
Apply source-name resolution (strip `_X[0-9A-Z]+` suffixes).

---

## 3. Classification → Recommended Implementation

| Classification   | CDS Implementation                          | Notes                        |
|------------------|---------------------------------------------|------------------------------|
| `table_simple`   | CDS view (`define view`)                    | Inline the SELECT logic      |
| `scalar_simple`  | CDS expression (inline in consuming view)   | Map functions 1:1            |
| `table_window`   | Requires architect review                   | Document for manual impl     |
| `procedural`     | Requires architect review                   | Manual translation           |
| `side_effecting` | **Cannot migrate to CDS** — manual review   | Flag as high severity        |
| `ce_function`    | Requires architect review                   | CE functions don't exist in CDS |

---

## 4. CDS Translation by Classification

### 4.1 `table_simple` → CDS View

If the function is a straight SELECT with filters, it maps directly to a CDS view.

**Example**: `CA_TF_D_FI_CFIN_RECON_X40` contains a subquery with `ROW_NUMBER()`,
so it is actually `table_window`, not `table_simple`.

For a hypothetical simple function:
```sql
FUNCTION SIMPLE_FUNC() RETURNS TABLE (BUKRS NVARCHAR(4), BELNR NVARCHAR(10))
AS BEGIN
  RETURN SELECT BUKRS, BELNR FROM BKPF WHERE GJAHR >= '2020';
END;
```

CDS equivalent:
```abap
@AbapCatalog.sqlViewName: 'ZBVSIMPLEFUNC'
@AbapCatalog.compiler.compareFilter: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Simple Function Migration'
define view ZBV_SimpleFunc
  as select from bkpf as a
{
    key a.bukrs,
    key a.belnr,
        a.gjahr
}
where a.gjahr >= '2020'
```

### 4.2 `table_window` → Architect Review

When the function uses window functions (`ROW_NUMBER`, `RANK`, etc.), it cannot
be translated to a CDS view. Document the function in the **Architect Review**
section of the migration documentation for manual implementation.

**Example**: `CA_TF_D_FI_CFIN_RECON_X40` uses `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)`:

Document the original function signature, the window function logic, and the
recommended approach:

```
Architect Review Item:
  Function: CA_TF_D_FI_CFIN_RECON (resolved from CA_TF_D_FI_CFIN_RECON_X40)
  Classification: table_window
  Unsupported Construct: ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)
  Original Logic:
    SELECT mandt, bukrs, belnr, gjahr, msgguid, status
    FROM (
      SELECT ..., ROW_NUMBER() OVER (
        PARTITION BY mandt, bukrs, belnr, gjahr
        ORDER BY concat(end_date, end_time) DESC
      ) AS row_num
      FROM cfin_aif_idx_tbl
      WHERE ifname = 'AC_DOC' AND ...
    )
    WHERE row_num = 1
  Recommended: Implement as AMDP table function or custom ABAP class.
```

### 4.3 `procedural` / `side_effecting`

These cannot be migrated to CDS. Emit:
- High-severity warning
- Document the original function signature and purpose
- Recommend ABAP class method or BAdI implementation

---

## 5. HANA Type → ABAP CDS Return Type Mapping

| HANA Type        | CDS `returns` Type  |
|------------------|---------------------|
| `NVARCHAR(n)`    | `abap.char(n)`      |
| `NVARCHAR(3)` (mandt) | `abap.clnt`   |
| `NVARCHAR(4)` (gjahr) | `abap.numc(4)` |
| `INTEGER`        | `abap.int4`         |
| `DECIMAL(p,s)`   | `abap.dec(p,s)`     |
| `DATE`           | `abap.dats`         |

Note: When a field holds numeric-only content (e.g., GJAHR stores fiscal year
as '2020'), prefer `abap.numc(n)` over `abap.char(n)` for consistency with
SAP data dictionary conventions.

---

## 6. Output

For each analyzed function, produce:

```
{
  name: "CA_TF_D_FI_CFIN_RECON_X40",
  resolvedName: "CA_TF_D_FI_CFIN_RECON",
  classification: "table_window",
  parameters: [],
  returnColumns: [
    { name: "MANDT", hanaType: "NVARCHAR(3)", cdsType: "abap.clnt" },
    { name: "BUKRS", hanaType: "NVARCHAR(4)", cdsType: "abap.char(4)" },
    ...
  ],
  referencedTables: ["CFIN_AIF_IDX_TBL"],
  windowFunctions: ["ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)"],
  recommendedImplementation: "cds_table_function",
  warnings: [
    { code: "UNSUPPORTED_WINDOW", severity: "medium",
      message: "ROW_NUMBER requires architect review for manual implementation" }
  ]
}
```

---

## 7. Safety

- Flag `side_effecting` functions as **high severity** — these perform DML or
  external calls and cannot be replicated in CDS.
- Never emit deployment artifacts. Complex logic is documented in the Architect
  Review section of the migration documentation for manual implementation.
- Record every assumption in the migration plan.
