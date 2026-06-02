---
description: 'Rules for parsing SAP HANA .hdbcalculationview XML files. Covers data source extraction, node graph construction, formula classification, and source-name resolution.'
applyTo: '**/*.hdbcalculationview'
---

# Instruction: Parsing `.hdbcalculationview` Files

Use when: the user provides a `.hdbcalculationview` file for analysis or translation.

This file defines how to parse HANA calculation view XML and extract a structured
representation suitable for CDS DDL generation.

---

## 1. XML Namespace

The root element uses namespace `http://www.sap.com/ndb/BiModelCalculation.ecore`,
typically aliased as `Calculation`. Node types use `xsi:type` from the XML Schema
instance namespace. Always preserve namespace awareness when parsing.

---

## 2. Extraction Steps (Ordered)

### Step 1 — Identify the Calculation View Metadata

From the root `<Calculation:scenario>`:
- `@id` → view identifier (e.g., `FE_SumByGL`)
- `@dataCategory` → `CUBE` (aggregation view) or `DIMENSION` (attribute view)
- `@outputViewType` → `Aggregation`, `Projection`, etc.
- `<descriptions @defaultDescription>` → human-readable label
- `<descriptions/comment @text>` → additional comments

### Step 2 — Extract Data Sources

Path: `/Calculation:scenario/dataSources/DataSource`

For each `<DataSource>`:
- `@id` → data source alias used in calculation nodes
- `<resourceUri>` → the underlying table or view name
- `@type` → if `TABLE_FUNCTION`, it references a HANA function (not a raw table)

**Data source classification (CRITICAL):**
- **`table`** — a raw database table (synonym). Gets `ZTF_` + `ZCL_` + `ZBV_`.
  Identified by: has a suffix like `_X40`, or is a known SAP table name.
- **`calcview`** — another calculation view consumed as a data source. Gets
  **NO** `ZTF_`/`ZCL_`/`ZBV_`. Instead, reference its already-migrated CDS
  entity (`ZBV_`, `ZCV_`, or `ZOV_`) directly in composite or consumption views.
  Identified by: name matches a known `.hdbcalculationview` in the project
  (e.g., `CF_PaymentTerm`, `ACDOCA_Info`, `CompanyCodeInfo`), or has no suffix
  and is not a known SAP table.
- **`function`** — a HANA table function. Identified by `@type="TABLE_FUNCTION"`.

**Source-name resolution rule**: If the `resourceUri` or `@id` contains a trailing
suffix matching regex `_X[0-9A-Z]+` (e.g., `ACDOCA_X40`):
- `originalName` = the full token (e.g., `ACDOCA_X40`)
- `resolvedName` = token with suffix stripped (e.g., `ACDOCA`)
- `sourceSuffix` = the suffix (e.g., `_X40`)
- `schemaName` = derived from suffix: `SAP<SFX>_R` (e.g., `SAPX40_R`)
- The CDS generator creates a table function (`ZTF_ACDOCA_X40`) that reads from
  `SAPX40_R.ACDOCA`, and the base view selects from the table function.
- The base view entity name preserves the original name: `ZBV_ACDOCA_X40`

**Schema resolution from `.hdbsynonym` files**: When a synonym has **no suffix**
(e.g., `LFB1`, `KNB1`, `T030H`), the schema cannot be derived from the name
alone. If the user provides an `.hdbsynonym` file, look up the synonym entry
to extract the schema:

```json
"LFB1": {
  "target": {
    "object": "LFB1",
    "schema": "SAPX40_R"
  }
}
```

- The `"schema"` field gives the exact HANA schema (e.g., `SAPX40_R`).
- The `"object"` field gives the real table name in that schema.
- When the schema follows the `SAP<SFX>_R` pattern, you can reverse-derive
  the suffix: `SAPX40_R` → `_X40`. Use this to construct artifact names
  (e.g., `ZTF_LFB1_X40`, `ZBV_LFB1_X40`).
- When the schema does NOT follow `SAP<SFX>_R` (e.g., `MIGADP`, `BW4_XSA`),
  the synonym points to a non-standard schema. Emit a `SCHEMA_NON_STANDARD`
  warning and document the schema in the migration plan. The architect must
  determine the correct cross-schema access strategy.
- If no `.hdbsynonym` file is provided and the synonym has no suffix, emit a
  `SCHEMA_UNKNOWN` warning (the current behavior: "TODO: Schema unknown").

Record: `{ id, originalName, resolvedName, sourceSuffix, schemaName, type }`

### Step 3 — Extract Local Variables and Input Parameters

Path: `/Calculation:scenario/localVariables/variable`

For each `<variable>`:
- `@id` → variable name (e.g., `VAR_COMPANY_CODE`, `IP_POSTING_DATE`)
- `@parameter="true"` → marks an input parameter (vs. a variable/filter)
- `<variableProperties>`:
  - `@datatype` → HANA type (`NVARCHAR`, `DATE`, etc.)
  - `@length`, `@scale` → type attributes
  - `@mandatory` → `true`/`false`
  - `@defaultValue` or `@defaultExpressionLanguage` + `<defaultRange @lowValue>`
- `<selection>`:
  - `@type` → `SingleValue`, `Interval`, `Range`, or `MultiValue`
  - `@multiLine` → `true`/`false`
- `<valueDomain>`:
  - `@type` → `AttributeValue`, `Date`, etc.
  - `<attribute @name>` → the column that provides value-help (e.g., `RBUKRS`)

**CDS Parameter Mapping Rules**:

| HANA `selection/@type` | CDS Parameters Generated            | WHERE Pattern                                 |
|------------------------|--------------------------------------|-----------------------------------------------|
| `SingleValue`          | `p_<name> : <type>`                  | `a.col = :p_name`                             |
| `Interval`             | `p_<name>_low`, `p_<name>_high`      | `a.col >= :p_low and a.col <= :p_high`        |
| `Range`                | `p_<name>_low`, `p_<name>_high`      | Same as Interval                              |
| `MultiValue`           | Emit warning `MANUAL_MULTI_VALUE`    | Cannot represent lists in CDS parameters      |

- `parameter="true"` variables → always become CDS `with parameters` entries.
- Regular variables (no `parameter="true"`) → become CDS parameters when they are
  referenced in filters via `$$VAR_NAME$$` or bound to `<localVariable>` in the
  logical model.
- HANA type `DATE` → `abap.dats`; `NVARCHAR(n)` → `abap.char(n)`.

### Step 4 — Extract Calculation Nodes

Path: `/Calculation:scenario/calculationViews/calculationView`

For each `<calculationView>`:
- `@id` → node name (e.g., `Projection_3`, `Join_1`)
- `@xsi:type` → node type:

| xsi:type                          | CDS Equivalent      |
|-----------------------------------|---------------------|
| `Calculation:ProjectionView`      | Base view (`ZBV_`)  |
| `Calculation:JoinView`            | Join view           |
| `Calculation:AggregationView`     | Aggregation / dedup view (see §4d) |
| `Calculation:UnionView`           | `UNION ALL` view    |
| `Calculation:RankView`            | Requires architect review |

#### 4d. Dedup Aggregation Nodes (CRITICAL)

A `Calculation:AggregationView` node that exposes **only attributes** (no
measures / no `aggregationType` on any `viewAttribute`) acts as a **dedup
node** — it performs an implicit `SELECT DISTINCT` over its output columns.

This is common when:
- A table has multiple rows per business key (e.g., factoring table with
  one row per invoice but the join only needs one row per customer/company).
- The scenario-level `outputViewType="Aggregation"` with
  `dataCategory="DIMENSION"` deduplicates the entire final output.

**Translation rule:** Every such node MUST become a CDS `GROUP BY` on all
SELECT fields. Without this, downstream joins will fan out and produce
incorrect row counts.

**Detection checklist:**
1. Node type is `Calculation:AggregationView`.
2. No `viewAttribute` has `aggregationType` set.
3. No `<baseMeasures>` or `<calculatedMeasures>` in the node.
→ Emit `GROUP BY <all fields>` in the corresponding CDS view.

**Also check scenario-level:** If the `<Calculation:scenario>` element has
`outputViewType="Aggregation"` and `dataCategory="DIMENSION"`, the **final
output view** (`ZOV_`) must also include `GROUP BY` on all fields — even if
the logical model node itself is a `JoinView`, not an `AggregationView`.

#### 4a. View Attributes

Path: `./viewAttributes/viewAttribute`
- `@id` → field name

#### 4b. Calculated View Attributes

Path: `./calculatedViewAttributes/calculatedViewAttribute`
- `@id` → calculated field name
- `@datatype`, `@length` → output type
- `@expressionLanguage` → `SQL` or `COLUMN_ENGINE`
- `<formula>` → the expression text

**Classification**:
- If formula uses only `midstr`/`SUBSTRING`/`CONCAT`/`CASE`/`LEFT`/`RIGHT`/
  `LOCATE`/`IFNULL`/`COALESCE`/`REPLACE`/`LENGTH`/`ABS`/`ROUND`
  → `emit_cds_expr` (translate to CDS equivalent; LOCATE→instr, IFNULL→coalesce)
- If formula uses `ADD_DAYS`/`DAYS_BETWEEN` on DATS-typed columns
  → `emit_cds_expr` (use `dats_add_days()`)
- If formula uses `DAYNAME`/`DAYOFYEAR`/`DAYOFWEEK`/`ROW_NUMBER`/`RANK`/
  `LAST_DAY`/`LAG`/`LEAD`/`WEEKDAY`
  → `emit_in_amdp` (compute in AMDP SQLScript, NOT in TF returns directly)
- If formula uses `TO_NVARCHAR(x, 'YYYYMMDD')` on a date value
  → `emit_with_review` — use `cast(x as abap.char(8))`
- If formula uses `DECIMAL_SHIFT(amount, currency)` as a standalone computed attribute
  → `emit_decimal_shift` — map to CDS `decimal_shift()` function in a **dedicated ZOV
  on top of the aggregating ZOV** (never in the same view as `sum()`). See
  `cds-views.instructions.md` §5.4.1 for syntax and placement rules.

#### 4c. Input Node and Attribute Mappings

Path: `./input`
- `@node` → the source node (e.g., `ACDOCA_X40`, `Projection_1`)

Path: `./input/mapping[@xsi:type='Calculation:AttributeMapping']`
- `@target` → field name in current node
- `@source` → field name in source node

These mappings define how fields flow between nodes. For joins, they also define
which fields come from which side.

**CRITICAL — Projection Fidelity Rule (applies at ALL CDS layers):**

When a mapping shows `target="ALIAS" source="REAL_COL"`, the `source` is the
actual column name in the feeding node and `target` is the alias given to it
in the current node. This distinction must be preserved at every CDS layer:

| Layer | Usage |
|-------|-------|
| TF/AMDP | Always use `source` (the real DB column name). Never use `target` aliases. |
| CDS base/composite/consumption view | Select `<alias>.<source_col> as <target>` — raw column with the logical alias. |

Examples:
- `<mapping target="BUKRS" source="COMPANY_CODE"/>` → CDS: `A.COMPANY_CODE as BUKRS`
- `<mapping target="FI_POST_DATE" source="TRANSACTION_DATE"/>` → CDS: `A.TRANSACTION_DATE as FI_POST_DATE`
- `<mapping target="FACTORED_KUNNR" source="KUNNR"/>` → TF: `KUNNR`, CDS view: `A.KUNNR as FACTORED_KUNNR`

**When target = source** (identity mapping like `<mapping target="BUKRS" source="BUKRS"/>`),
no alias is needed in CDS — just `A.BUKRS`.

This rule also applies transitively: if a field passes through multiple intermediate
nodes, trace the `source` at each hop until the raw table is reached. The final
`source` (raw column) goes in the CDS SELECT; the top-level `target` (logical name)
becomes the CDS alias.

#### 4d. Filters

Path: `./filter` (text content) or `@filterExpressionLanguage`
- Extract the raw filter text.
- Detect `$$PARAM$$` placeholders using regex `\$\$([A-Z0-9_]+)\$\$`.
- Replace `$$PARAM$$` with `:p_<lowercase_param>` in generated CDS.
- Replace `TO_NVARCHAR('$$PARAM$$','YYYYMMDD')` with `:p_param` (when param is
  typed as `abap.dats`, it's already YYYYMMDD).

#### 4e. Join-Specific Attributes

For `Calculation:JoinView`:
- `@cardinality` → `C1_N`, `CN_1`, `C1_1`, `CN_N` (informational)
- `@joinType` → `leftOuter`, `inner`, `rightOuter`
- `<joinAttribute @name>` → join key column names

A join node has TWO `<input>` children — left and right side.

### Step 5 — Extract Logical Model

Path: `/Calculation:scenario/logicalModel`

The logical model defines the final output of the calculation view.

#### 5a. Attributes (Output Columns)

Path: `//logicalModel/attributes/attribute`
- `@id` → output field name
- `@order` → display order
- `@keepFlag="true"` → field must appear in output
- `<localVariable>` → binds a variable to this attribute for filtering
- `<keyMapping @columnObjectName @columnName>` → traces field back to a node

#### 5b. Base Measures

Path: `//logicalModel/baseMeasures/measure`
- `@id` → measure name (e.g., `WSL`, `HSL`, `KSL`)
- `@aggregationType` → `sum`, `count`, `min`, `max`, `avg`
- `<unitCurrencyAttribute @attributeName>` → the currency/unit field
- `<currencyConversion>` → if present, indicates currency conversion is applied
- `<measureMapping @columnObjectName @columnName>` → traces to source node

**Currency Conversion Detection**:
If `<currencyConversion>` is present under a measure:
- Check `<currencyConversionTables>` for table references (e.g., `TCURR_X40`)
- If tables use suffixed names or non-standard schemas, emit `CURRENCY_CONVERSION`
  warning (high severity) — the CDS `currency_conversion()` built-in uses standard
  TCURR tables and may not match.
- If tables are standard (TCURR, TCURV, etc.), the CDS built-in can be used directly.

**CRITICAL — Attribute Resolution for `referenceDate`, `sourceCurrency`, `targetCurrency`:**

Elements like `<referenceDate><attribute attributeName="X"/></referenceDate>` refer to
**logical model attribute names**, NOT raw database column names. Apply the
**Projection Fidelity Rule** (§4c) to resolve the actual raw column each attribute
carries: trace back through all node mappings to the raw table `source` value.

**Example (FQM_FLOW_MemoRec):**
```xml
<!-- In Projection_1 input node: -->
<mapping target="FI_POST_DATE" source="TRANSACTION_DATE"/>
<!-- In currency conversion block: -->
<referenceDate><attribute attributeName="FI_POST_DATE"/></referenceDate>
```
→ Logical `FI_POST_DATE` carries `TRANSACTION_DATE`.
→ CDS field: `A.TRANSACTION_DATE as FI_POST_DATE`
→ CDS conversion param: `exchange_rate_date => cast( A.TRANSACTION_DATE as abap.dats )`

If `source = target` (identity mapping), the raw column name equals the logical name — no alias needed.

#### 5c. Logical-Model Calculated Attributes

Path: `//logicalModel/calculatedAttributes/calculatedAttribute`
- `@id` → calculated field name (e.g., `CC_RATE_TYPE`, `CC_MONTH_END_DATE`)
- `@hidden="true"` → intermediate calculation, not exposed to consumer
- `<keyCalculation>`:
  - `@datatype`, `@length` → output type
  - `@expressionLanguage` → `SQL` or `COLUMN_ENGINE`
  - `<formula>` → expression text

These are **global** calculated columns on the final output. They often contain
complex logic (fiscal calendar math, rate determination). Classify each formula
using the function mapping table in `cds-views.instructions.md`.

**Example from FE_SumByGL** (illustrative only — actual names/formulas come from input):

| Calculated Attribute     | Formula Pattern                      | Classification     |
|--------------------------|--------------------------------------|--------------------|
| `CC_FISCAL_PERIOD`       | `midstr("POPER", 2, 2)`             | `emit_cds_expr`    |
| `CC_CONVERSION_DATE`     | `TO_NVARCHAR($$IP_POSTING_DATE$$)`   | `emit_in_amdp`     |
| `CC_FIRST_DAY`           | `ADD_DAYS(date, -1*DAYOFYEAR+1)`     | `emit_in_amdp`     |
| `CC_FIRST_FRIDAY`        | `CASE DAYNAME(...)`                  | `emit_in_amdp`     |
| `CC_EXTRA_DAYS_IN_JAN`   | `DAYOFYEAR(TO_DATE(...))`            | `emit_in_amdp`     |
| `CC_NUMBER_OF_DAYS`      | `DAYOFYEAR($$IP_POSTING_DATE$$)`     | `emit_in_amdp`     |
| `CC_MONTH_END_DATE`      | Complex CASE + ADD_DAYS chain        | `emit_in_amdp`     |
| `CC_RATE_TYPE`           | `CASE CC_CONVERSION_DATE WHEN ...`   | `emit_in_amdp`     |

`emit_in_amdp` means the formula uses HANA-native functions (DAYNAME, DAYOFYEAR,
LAST_DAY, etc.) that are NOT available in CDS views but ARE available in AMDP
SQLScript. These are computed in the AMDP method and returned as table function
columns. See `.github/instructions/table-functions.instructions.md`.

---

## 3. Output Structure

The parser produces a structured extraction result with this schema:

```
{
  viewId: "<CalcViewId>",
  dataCategory: "CUBE" | "DIMENSION" | "DEFAULT",
  description: "<from view metadata>",

  dataSources: [
    { id: "<synonym>", originalName: "<synonym>", resolvedName: "<base_table>",
      suffix: "_<SFX>", schemaName: "SAP<SFX>_R", type: "table" | "view" }
  ],

  parameters: [
    { id: "<HANA_VAR_NAME>", isParameter: true|false, hanaType: "<HANA_TYPE>",
      selectionType: "SingleValue"|"Interval"|"Range"|"MultiValue",
      mandatory: true|false|null,
      valueDomainAttribute: "<FIELD>",
      cdsType: "abap.<type>",
      cdsName: "P_<NAME>" | cdsNames: ["P_<NAME>_LOW", "P_<NAME>_HIGH"] }
  ],

  nodes: [
    { id: "<NodeId>", type: "Projection"|"Join"|"Union"|"Aggregation",
      source: "<data_source_or_node_id>",
      viewAttributes: ["<FIELD1>", "<FIELD2>", ...],
      filter: "<translated_filter_expression>",
      calculatedAttributes: [
        { id: "<CC_NAME>", formula: "<original_formula>",
          classification: "emit_cds_expr"|"emit_in_amdp"|"emit_with_review"|"requires_review",
          cdsExpression: "<translated_expression>" }
      ]
    }
  ],

  logicalModelCalculatedAttributes: [
    { id: "<CC_NAME>", formula: "<original_formula>",
      classification: "emit_cds_expr"|"emit_in_amdp"|"emit_with_review"|"requires_review" }
  ],

  measures: [
    { id: "<FIELD>", aggregation: "sum"|"min"|"max"|"count",
      currencyField: "<CUKY_FIELD>", hasCurrencyConversion: true|false }
  ],

  topologicalOrder: ["<Node1>", "<Node2>", ...],

  warnings: [
    { code: "<WARNING_CODE>", severity: "high"|"medium"|"low",
      nodeId: "<node>", message: "<description>" }
  ]
}
```

> **Important:** All field names, node IDs, parameter names, and calculated
> attribute names must be derived from the actual input file. The schema above
> shows the structure — never hard-code specific field names from prior examples.

---

## 4. Filter Translation Rules

### 4.1 Parameter Placeholder Replacement

| HANA Pattern                                  | CDS Replacement                |
|-----------------------------------------------|--------------------------------|
| `$$<PARAM>$$`                                 | `:P_<PARAM>`                   |
| `TO_NVARCHAR('$$<PARAM>$$','YYYYMMDD')`       | `:P_<PARAM>`                   |
| `TO_DATE('$$<PARAM>$$')`                      | `:P_<PARAM>`                   |

When the parameter is typed `abap.dats`, it is already in `YYYYMMDD` format,
so `TO_NVARCHAR` and `TO_DATE` wrappers are unnecessary. The agent must
extract actual parameter names from the `<localVariables>` section of the
input file and apply these patterns accordingly.

### 4.2 Operator Mapping

| HANA            | CDS DDL          |
|-----------------|------------------|
| `=`             | `=`              |
| `!=`            | `<>`             |
| `<`, `>`, etc.  | Same             |
| `IN ('a','b')` | `= 'a' or = 'b'` |
| `AND`           | `and`            |
| `OR`            | `or`             |
| `NOT`           | `not`            |

### 4.3 Example — Filter Translation Pattern

HANA:
```sql
"<DATE_FIELD>" <= TO_NVARCHAR('$$<PARAM>$$','YYYYMMDD') and
"<FIELD_A>" = '<VALUE>' and
("<FIELD_B>" = '' or ("<FIELD_B>" != '' and "<FIELD_C>" > TO_NVARCHAR('$$<PARAM>$$','YYYYMMDD'))) and
"<FIELD_D>" != '000' and
"<AMT_FIELD>" != 0
```

CDS:
```abap
where A.<DATE_FIELD> <= :P_<PARAM>
  and A.<FIELD_A> = '<VALUE>'
  and ( A.<FIELD_B> = '' or ( A.<FIELD_B> <> '' and A.<FIELD_C> > :P_<PARAM> ) )
  and A.<FIELD_D> <> '000'
  and A.<AMT_FIELD> <> 0
```

> **Important:** The field names and filter values above are structural
> placeholders. The agent must derive actual field names, operators, and
> literal values from the `<filter>` elements in each calculation node.

### 4.4 Filter Placement — Per-Row vs Post-Aggregation Semantics

The `<filter>` element semantics depend on **which node type** contains it.
Translating these as plain CDS `WHERE` clauses without respecting the
distinction is the single biggest source of CDS↔HANA reconciliation breaks.

| Node type | `<filter>` fires | CDS equivalent |
|---|---|---|
| `AggregationView` | **Before** GROUP BY (per-row, on raw input) | `WHERE` on the aggregating view |
| `ProjectionView` | Per-row on the projected input | `WHERE` on the projection view |
| `JoinView` | Per-row on the join result, before further aggregation | `WHERE` on the join view |
| `logicalModel` `<filter>` | **After** all aggregation (HAVING-equivalent) | NEVER translate to CDS `WHERE` |

**Anti-pattern (Q14 / Lesson 13).** A filter on a HANA `logicalModel` like
`(GL_AMT_1 <> 0 OR GL_AMT_2 <> 0 OR GL_AMT_3 <> 0)` fires on the **aggregated**
amounts in HANA. Translating it as `WHERE` in the consumption CDS view fires
**before** the CDS aggregation, dropping rows where opposing items cancel
to zero across the GROUP BY (e.g. +100 / −100 = 0). These rows must be kept.

**Rule.** When translating a HANA `<filter>`:
1. Identify the parent node type (`AggregationView`, `ProjectionView`,
   `JoinView`, `logicalModel`).
2. `AggregationView` / `ProjectionView` / `JoinView` filters → CDS `WHERE`
   on the corresponding view.
3. `logicalModel` filters → DO NOT translate. Document the filter in the
   migration plan and let the BW query layer / consumer apply it. If the
   filter MUST be in CDS, model it as `HAVING` on the aggregating view,
   never as `WHERE` on the consumer.
4. If unsure, prefer omitting the filter over inserting a phantom `WHERE` —
   missing rows are diagnostic; phantom-dropped rows are silent corruption.

---

## 5. Topological Ordering

Build a DAG from node inputs and compute execution order using Kahn's algorithm:
1. Data source nodes (tables) have no dependencies → order 0.
2. Projection nodes depend on their `input/@node`.
3. Join nodes depend on both input nodes.
4. The logical model output depends on its `@id` node.

The topological order determines the sequence of CDS view creation and ensures
that base views are generated before the composite/consumption views that
reference them.
