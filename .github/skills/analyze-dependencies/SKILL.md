---
name: analyze-dependencies
description: 'Analyze SAP HANA .hdbcalculationview and .hdbfunction files to build a dependency graph, resolve table names, and determine topological order for CDS view generation. Use when parsing HANA artifacts before translation.'
---

# Skill: analyze-dependencies

Analyze `.hdbcalculationview` and `.hdbfunction` inputs to produce a dependency
graph and determine the correct generation order for CDS views.

---

## Purpose

Before translating, the agent must understand:
1. Which base tables are referenced (and their resolved names).
2. How calculation nodes depend on each other (DAG).
3. Which HANA functions are called and where.
4. What the correct build order is (topological sort).

---

## Input

- One or more `.hdbcalculationview` XML files
- Zero or more `.hdbfunction` files

---

## Analysis Steps

### Step 1: Extract Data Sources

For each calculation view, parse `/Calculation:scenario/dataSources/DataSource`:
- Record `@id` and `<resourceUri>`.
- Apply source-name resolution: if name matches `_X[0-9A-Z]+$`, strip suffix
  to produce `resolvedName`.
- Derive schema from suffix: `_<SFX>` → `SAP<SFX>_R` (e.g., `_X40` → `SAPX40_R`).
- **If a synonym has no suffix** (e.g., `LFB1`, `KNB1`), check the `.hdbsynonym`
  file (if provided) to look up the schema. The synonym entry’s `"schema"` field
  gives the HANA schema directly. If the schema follows `SAP<SFX>_R`, reverse-derive
  the suffix to construct artifact names (e.g., `SAPX40_R` → `_X40` → `ZTF_LFB1_X40`).
  If the schema is non-standard (e.g., `MIGADP`, `BW4_XSA`), emit `SCHEMA_NON_STANDARD`.
  If no synonym file is available, emit `SCHEMA_UNKNOWN`.
- **Classify as `table` or `calcview`:**
  - `table` — raw database table (synonym). Gets `ZTF_` + `ZCL_` + `ZBV_`.
  - `calcview` — another calculation view. Gets NO `ZTF_`/`ZCL_`/`ZBV_`. Instead,
    reference the **already-migrated CDS entity** (`ZBV_`, `ZCV_`, or `ZOV_`)
    directly in composite or consumption views.

**How to distinguish table from calcview:**
- If the `resourceUri` matches a known `.hdbcalculationview` in the project, it’s a `calcview`.
- If it has no suffix and its name matches a known calc view (e.g., `CF_PaymentTerm`,
  `ACDOCA_Info`), it’s a `calcview`.
- Otherwise, assume `table` (with suffix indicating cross-schema access).

### Step 2: Build Node Graph

For each `calculationView` node:
- Record `@id`, `@xsi:type`, and `input/@node` references.
- Create directed edges: `input/@node` → current node.
- If a node references a function (in formulas), add a function dependency edge.

For the logical model:
- The output node (`logicalModel/@id`) depends on its source node.
- Calculated attributes may reference other calculated attributes by name.

### Step 3: Detect Functions

Scan all formulas and filter expressions for function references:
- Direct function calls (e.g., `CA_TF_D_FI_CFIN_RECON_X40(...)`)
- CE function patterns (`CE_JOIN`, `CE_PROJECTION`, etc.)

For each detected function:
- If a matching `.hdbfunction` file was provided, link it.
- If not provided, emit a `MISSING_FUNCTION` warning.

### Step 4: Topological Sort

Run Kahn's algorithm on the node graph:
1. Initialize in-degree for each node.
2. Enqueue nodes with in-degree 0 (data sources / tables).
3. Process queue: for each node, decrement in-degree of dependents.
4. If all nodes are processed, return the topological order.
5. If nodes remain (cycle), emit `CYCLE_DETECTED` warning (high severity)
   and list the cycle members.

### Step 5: Determine CDS View Count and Layering

Based on the graph, recommend how many CDS views to generate:

| Pattern                              | CDS Views              |
|--------------------------------------|------------------------|
| Single table, no joins               | 1 TF + 1 AMDP + 1 base |
| Single projection, no joins          | 1 TF + 1 AMDP + 1 base + 1 consumption |
| Multiple tables + 1 join             | N (TF + AMDP + base) + 1 composite + 1 consumption |
| Multiple tables + chained joins      | N (TF + AMDP + base) + M composite + 1 consumption |
| Union nodes                          | N (TF + AMDP + base) + 1 union view  |
| Includes other calc views as sources | Reference migrated CDS entities in composite/consumption |

Favor fewer views when logic is simple. Each view should have a clear responsibility.

**CRITICAL LAYERING RULES:**
- `ZTF_` + `ZCL_` are ONLY for raw tables — never for joins or calc views.
- `ZBV_` selects from exactly ONE `ZTF_` — no joins.
- All joins happen in `ZCV_` (composite) or `ZOV_` (consumption) views.
- Data sources that are other calculation views are referenced as their
  migrated CDS entity in `ZCV_`/`ZOV_` — NOT wrapped in new `ZTF_`/`ZBV_`.
- The final output of a multi-table calc view is ALWAYS `ZCV_` or `ZOV_`, never `ZBV_`.

### Step 6: Cross-View Shared Artifact Detection

When analyzing **multiple calculation views** in a batch, the agent MUST track
which raw tables have already been processed.

**Before generating any TF/AMDP/BV for a table:**
1. Check the shared artifact registry (or scan `tmp/` for existing `ZTF_`/`ZBV_` files).
2. If the table already has a TF/AMDP/BV triple from a previously processed view:
   - Do NOT generate new TF/AMDP/BV files.
   - Reference the existing `ZBV_` directly in the new composite/consumption view.
   - If the new consumer needs additional fields, **update** the existing
     TF/AMDP/BV to include them (field additions only — never remove fields).
3. Record the new consumer in the shared artifact registry.

**Shared Artifact Registry format:**
```
sharedArtifacts: [
  {
    table: "<SYNONYM>",
    schema: "<SCHEMA>",
    tfEntity: "ZTF_<SYNONYM>",
    bvEntity: "ZBV_<SYNONYM>",
    sqlViewName: "<SQL_VIEW_NAME>",
    generatedIn: "tmp/<FirstCalcViewId>/",
    consumers: ["<CalcView1>", "<CalcView2>", ...],
    fields: ["MANDT", "FIELD1", "FIELD2", ...]
  }
]
```

**SQL View Name Registry:**
Maintain a registry of all assigned `@AbapCatalog.sqlViewName` values to prevent
collisions. Before assigning a new SQL view name, verify it does not already
exist in the registry. SQL view names must be unique, ≤ 16 characters, uppercase
letters only.

---

## Output

The output is a structured dependency analysis. The following shows the schema
with placeholder values — actual content is derived from the input file:

```
{
  dataSources: [
    { id: "<SYNONYM1>", resolvedName: "<TABLE1>", suffix: "<SFX>", schemaName: "SAP<SFX>_R", type: "table" },
    { id: "<SYNONYM2>", resolvedName: "<TABLE2>", suffix: "<SFX>", schemaName: "SAP<SFX>_R", type: "table" }
    // ... one entry per data source in the calculation view
  ],

  nodes: [
    { id: "<ProjectionNode>", type: "Projection", inputs: ["<SYNONYM1>"],
      hasFilter: true, hasCalculatedFields: true },
    { id: "<ProjectionNode>", type: "Projection", inputs: ["<SYNONYM2>"],
      hasFilter: true, hasCalculatedFields: false },
    { id: "<JoinNode>", type: "Join", inputs: ["<ProjectionNode1>", "<ProjectionNode2>"],
      joinType: "leftOuter" }
    // ... one entry per calculation node
  ],

  logicalModelNode: "<FinalJoinOrProjectionNode>",

  functions: [],

  topologicalOrder: [
    "<SYNONYM1>", "<SYNONYM2>",
    "<ProjectionNode1>", "<ProjectionNode2>",
    "<JoinNode>"
  ],

  recommendedViewCount: "<N>",
  // ZTF_<SYNONYM1> (table function for <TABLE1>, schema SAP<SFX>_R),
  // ZBV_<SYNONYM1> (base view on ZTF_<SYNONYM1>),
  // ZTF_<SYNONYM2> (table function for <TABLE2>),
  // ZBV_<SYNONYM2> (base view on ZTF_<SYNONYM2>),
  // ZCV_<MEANINGFULNAME> (composite: join of base views),
  // ZOV_<MEANINGFULNAME> (consumption: aggregation/output)

  warnings: [
    { code: "SOURCE_NAME_RESOLUTION", severity: "low",
      message: "<SYNONYM1> → <TABLE1> (suffix stripped)" }
  ],

  sharedArtifacts: [
    { table: "<SYNONYM>", schema: "SAP<SFX>_R",
      tfEntity: "ZTF_<SYNONYM>", bvEntity: "ZBV_<SYNONYM>",
      sqlViewName: "<SQL_VIEW_NAME>",
      generatedIn: "tmp/<CalcViewId>/",
      consumers: ["<CalcView1>", "<CalcView2>"],
      fields: ["MANDT", "FIELD1", "FIELD2"] }
  ],

  sqlViewNameRegistry: [
    { sqlViewName: "<ZBVSKATX>", cdsEntity: "ZBV_SKAT_X40" },
    { sqlViewName: "<ZOVGLACCTINFO>", cdsEntity: "ZOV_GLACCOUNTINFO" }
  ]
}
```

> **Important:** The structure above is a template. The actual output will
> have as many data sources, nodes, and warnings as the input requires.
> All identifiers must be derived from the parsed XML.

---

## Integration with Translation Pipeline

The dependency analysis output feeds directly into `translate-calculation-view`:
1. `topologicalOrder` determines the sequence of CDS view generation.
2. `dataSources[].resolvedName` provides the `select from` targets.
3. `recommendedViewCount` guides the view stack design.
4. `warnings` are merged into the migration plan.
5. `sharedArtifacts` prevents duplicate TF/AMDP/BV generation across views.
6. `sqlViewNameRegistry` prevents SQL view name collisions.

---

## Visualization (Optional)

If requested, produce a mermaid diagram:

```mermaid
flowchart TD
    T1[TABLE_1] --> P1[Projection_1]
    T2[TABLE_2] --> P2[Projection_2]
    T3[TABLE_3] --> P3[Projection_3]
    P1 --> J1[Join_1]
    P2 --> J1
    P3 --> J2[Join_2]
    J1 --> J2
    J2 --> OUT[Output / Logical Model]
```

> **Important:** The diagram above shows a structural pattern. The actual
> diagram must reflect the nodes and edges parsed from the input file.

Rules for mermaid:
- One node per line.
- Edges use `-->` (standard arrow).
- No literal `\n` in labels.
- Node labels in brackets `[]` for rectangles or `([])` for stadiums.
