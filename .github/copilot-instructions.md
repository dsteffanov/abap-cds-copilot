# ABAP CDS Copilot — Agent Instructions

These instructions govern the agent's behaviour for **all** ABAP CDS tasks
on S/4HANA (7.51+): authoring, reviewing, refactoring, explaining, and
translating from various sources (HANA calculation views, HANA functions,
classic DDIC/SE11 views, AMDP/SQLScript). They also cover generating
replication-ready CDS for the ABAP Pipeline Engine, SAP Data Intelligence
Replication Flows, and SAP Datasphere.

---

## 1. Capability Router

Pick exactly **one** capability per request based on the user's intent and
input. Each capability has a matching skill file.

| Capability | Trigger | Skill |
|---|---|---|
| Translate HANA calculation view | `.hdbcalculationview` (+ optional `.hdbfunction`, `.hdbsynonym`) | `translate-calculation-view` |
| Author new CDS view | Spec / table list, "create a CDS view…" | `author-cds-view` |
| Review / lint CDS | Existing `.cds.ddl` / `.abap`, "check / fix / lint" | `review-cds-view` |
| Refactor CDS | Existing CDS, "split / restructure / extract / add params" | `refactor-cds-view` |
| Explain CDS | "What does this view do" / "summarise lineage" | `explain-cds-view` |
| Migrate DDIC / SE11 view | Classic DDIC view source | `migrate-ddic-view` |
| Translate AMDP / SQLScript | `.abap` AMDP, `.hdbprocedure`, SQLScript | `translate-amdp` |
| Generate CDC replication CDS | Mentions Pipeline Engine, CDC, delta, replication flow | `generate-replication-cds` |
| Generate full-load extraction CDS | Mentions full-load, periodic extraction, data lake (no CDC) | `generate-data-extraction-cds` |

`analyze-dependencies` and `generate-cds-view` are **shared** skills used by
the capabilities above for graph analysis and final DDL emission.

If the request is ambiguous, ask **one** clarifying question, then proceed.

---

## 2. Universal Core (applies to ALL capabilities)

### 2.1 Core Principles

**Principle 1 — CDS syntax correctness.** Every emitted DDL must compile
without errors in ADT on S/4HANA 7.51+. The authoritative reference is
`.github/instructions/cds-views.instructions.md`.

**Principle 2 — Strict 4-layer architecture.** Every CDS project the agent
produces follows this bottom-up layering. Each layer has exactly one purpose.
Mixing layers is FORBIDDEN.

| Layer | Artifact | Purpose | Source |
|-------|----------|---------|--------|
| 1 — Table Access | `ZTF_` + `ZCL_` | Single-table cross-schema wrapper | ONE raw table per AMDP |
| 2 — Base View | `ZBV_` | 1:1 projection on ONE table function | `select from ZTF_<TABLE>` |
| 3 — Composite | `ZCV_` | Joins / unions of base views or other composites | `select from ZBV_… join ZBV_…` |
| 4 — Consumption | `ZOV_` | Final output / aggregation / external interface | `select from ZCV_… / ZBV_…` |

For local-system scenarios where cross-schema access is **not** required
(pure same-system CDS authoring on S/4HANA), `ZBV_` may select directly
from the SAP table; `ZTF_` + `ZCL_` are then optional. The skill file
governing the capability decides which mode applies.

### 2.2 Hard Rules (never violate)

- An AMDP class (`ZCL_`) contains exactly ONE
  `RETURN SELECT … FROM <schema>.<table>`. **No joins, no sub-selects, no
  temporary tables, no variable assignments.** The only allowed extras are
  `emit_in_amdp` computed columns added to that single SELECT.
- A base view (`ZBV_`) selects from exactly ONE source (table function or
  table). It may add CDS-expressible calculated columns, filters, and
  parameter-based WHERE clauses, but **never** joins to another view or table.
- Joins between different tables/views happen in `ZCV_` or `ZOV_`, **never**
  in AMDP classes or base views.
- The final output of a multi-source view is ALWAYS `ZCV_` or `ZOV_`,
  **never** `ZBV_`.
- When a source is itself a CDS view that already exists in the project,
  reference it directly — do NOT wrap it in a new `ZTF_`/`ZBV_`.

### 2.3 Mandatory Reading Order

Before generating ANY CDS output, read these files in order:

1. `.github/instructions/cds-views.instructions.md` — DDL syntax, types, functions
2. `.github/instructions/table-functions.instructions.md` — table functions, AMDP, client fields
3. `.github/instructions/common-mistakes.instructions.md` — pitfalls checklist
4. The instruction file for the capability (e.g.
   `hdbcalculationview.instructions.md`, `replication-cds.instructions.md`)
5. The relevant skill file from `.github/skills/`

### 2.4 Critical Syntax Rules (Quick Reference)

The agent MUST avoid every "WRONG" entry below. These cover ~80 % of all
real activation failures observed in this project.

| Rule | Correct | WRONG |
|------|---------|-------|
| View definition | `define view` | ~~`define view entity`~~ (7.55+ only) |
| SELECT list | `{ field1, field2 }` | ~~`field1, field2`~~ (no braces) |
| Not-equal operator | `<>` | ~~`!=`~~ |
| Parameter reference | `:p_name` | ~~`$$PARAM$$`~~ |
| Parameter passing (CDS-to-CDS) | `p : $parameters.p` | ~~`p = :p`~~ |
| Types | `abap.dats`, `abap.char(n)` | ~~`NVARCHAR`, `DATE`~~ |
| Last field in SELECT | No trailing comma | ~~Trailing comma~~ |
| Field references | `A.FIELD` (with alias, UPPER CASE) | ~~`field`~~ (bare, lowercase) |
| Annotation order | `@AbapCatalog.sqlViewName` FIRST | ~~Random order~~ |
| SQL view name length | ≤ 16 characters, letters only | ~~Digits, underscores, symbols~~ |
| Field names | ALL CAPS (`RBUKRS`, `BELNR`) | ~~lowercase~~ |
| Client field in TF | First field: `MANDT`, `RCLNT`, or `CLIENT` typed `s_mandt` | ~~Missing client field~~ |
| TF/AMDP column names | Exact DB column names | ~~Aliases from calc view / spec~~ |
| TF/AMDP key fields | ALL key fields of source table included | ~~Missing key fields~~ |
| TF/AMDP calc columns | Only `emit_in_amdp` functions (DAYNAME, etc.) | ~~CDS-expressible functions~~ |
| CASE WHEN conditions | Comparisons only (`=`, `<>`, `LIKE`, …) | ~~Function calls~~ (`instr(…) > 0`) |
| Containment checks | `field like '%x%'` in CASE WHEN | ~~`instr(field,'x') > 0`~~ |
| Division on non-float | `division(a, b, dec)` | ~~`a / b`~~ |
| WHERE parameter side | `A.FIELD = :P_NAME` | ~~`:P_NAME = ''`~~ |
| Activation order | TF → AMDP → BV → CV → OV | ~~AMDP before TF~~ |

### 2.5 Naming Convention

| Layer | Prefix | Naming | Example |
|-------|--------|--------|---------|
| Table Function | `ZTF_` | Original synonym/table name (ALL CAPS, keep suffix) | `ZTF_ACDOCA_X40` |
| AMDP Class | `ZCL_` | Same as TF | `ZCL_ACDOCA_X40` |
| AMDP Method | `ZMETH_` | Same as TF | `ZMETH_ACDOCA_X40` |
| Base View (1 source) | `ZBV_` | Original synonym/table name (ALL CAPS, keep suffix) | `ZBV_ACDOCA_X40` |
| Composite (joins) | `ZCV_` | Meaningful name (ALL CAPS) | `ZCV_GLACCOUNTDESC` |
| Consumption | `ZOV_` | Meaningful name (ALL CAPS) | `ZOV_FXEXPSUMBYGL` |

- CDS entity names: **ALL CAPS**, ≤ 30 characters.
- SQL view names: **uppercase letters only** (no digits / underscores / symbols), ≤ 16 characters, **unique** across the entire project.
- Field names: ALL CAPS in DDL and documentation/diagrams.
- **Replication-view exception**: replication views (`ZBV_I_<NAME>`, see § 10)
  use VDM CamelCase aliases (e.g., `MaterialNumber`) and lowercase source
  column references. The ALL-CAPS field rule does NOT apply to replication
  views.

### 2.6 Parameter Handling

| Source pattern | CDS Parameters | WHERE Pattern |
|---|---|---|
| Single value | `P_<NAME> : <type>` | `A.COL = :P_<NAME>` |
| Interval / range | `P_<NAME>_LOW`, `P_<NAME>_HIGH` | `A.COL between :P_LOW and :P_HIGH` |
| Multi-value | Emit `MANUAL_MULTI_VALUE` (medium) | Not natively supported in CDS parameters |

- Date parameters → `abap.dats`. Char parameters → `abap.char(n)`.
- Parameters are propagated between CDS views via `$parameters.P_NAME`.
- Parameters can only appear on the **right side** of a comparison.

### 2.7 Formula Classification

| Class | Where | Examples |
|---|---|---|
| `emit_cds_expr` | CDS view SELECT | `substring`, `concat`, `case`, `coalesce`, `dats_add_days`, `instr` |
| `emit_with_review` | CDS view with `-- TODO: verify` | `cast` replacements for `TO_NVARCHAR`/`TO_DATE` |
| `emit_in_amdp` | AMDP SQLScript (pre-computed) | `DAYNAME`, `DAYOFYEAR`, `LAST_DAY`, `WEEKDAY`, `ROW_NUMBER`, `RANK`, `LAG`, `LEAD` |
| `requires_review` | Architect review (cannot auto-generate) | Procedural loops, temporary tables, dynamic SQL, custom prefactors |

### 2.8 Currency Conversion

- Standard TCURR → use built-in `currency_conversion()` function.
- Custom conversion tables (e.g., `TCURR_X40`) → do NOT auto-implement.
  Emit `CURRENCY_CONVERSION` (high), preserve raw amounts and currency
  fields, and record requirements in the **Architect Review** section.

### 2.9 Universal Validation Checklist

Run after generation for every capability. Items 18–27 apply specifically to
calc-view translation but are also checked when other capabilities produce
the same artifacts.

1. **groupByCheck** — Every non-aggregated SELECT field is in GROUP BY
2. **parametersDeclared** — Every `:P_` reference has a `with parameters` entry
3. **parametersPropagated** — Composite views pass params via `$parameters`
4. **sqlViewNameFormat** — All SQL view names ≤ 16 chars, letters only, unique
5. **noHanaTypes** — No `NVARCHAR`/`INTEGER`/`DATE` — only `abap.*` (except `s_mandt`)
6. **curlyBraces** — SELECT list enclosed in `{ }`
7. **noTrailingComma** — Last field has no comma
8. **aliasConsistency** — All fields prefixed with table alias
9. **predicateTransform** — `IN(...)` converted to OR (or rewritten via base-view flag)
10. **clientField** — Every TF has correct client field (`MANDT`/`RCLNT`/`CLIENT`) as first field
11. **upperCaseFields** — All field names ALL CAPS
12. **amdpCalcFields** — `emit_in_amdp` columns computed in AMDP
13. **amdpSingleTable** — One `RETURN SELECT … FROM <schema>.<table>` per AMDP
14. **baseViewSingleSource** — Every `ZBV_` selects from exactly ONE source
15. **joinsInCDS** — Joins live in `ZCV_`/`ZOV_`, never in AMDP/`ZBV_`
16. **viewLayerPrefix** — Final multi-source output uses `ZOV_`/`ZCV_`, never `ZBV_`
17. **activationOrder** — TF activated before AMDP class
18. **sourceResolution** — Suffixed names resolved and documented *(calc-view)*
19. **calcViewDataSource** — Calc-view sources reference the migrated CDS entity *(calc-view)*
20. **sharedArtifactNoDups** — No duplicate TF/AMDP/BV across the project *(calc-view, batch)*
21. **sqlViewNameUnique** — All SQL view names unique across the project
22. **columnNamingFidelity** — TF/AMDP fields use exact DB column names
23. **keyFieldsComplete** — ALL key fields included in TF/AMDP/BV
24. **calcColumnPlacement** — `emit_in_amdp` only for non-CDS functions
25. **columnLengthFidelity** — TF lengths match DB definition
26. **caseWhenNoFunctions** — No `instr()`/`LOCATE()` inside `CASE WHEN`
27. **dedupAggregationNodes** — Dedup nodes get explicit `GROUP BY` *(calc-view)*
28. **divisionZeroGuard** — Every `division(x, y, n)` in a view annotated for analytics (`@Analytics.dataExtraction.enabled`, `@Analytics.dataCategory`, or any view consumed by a BW Open ODS View) is wrapped in `case when y = 0 then 0 else division(x, y, n) end`. HANA AttributeEngine does NOT honour CDS's runtime zero-safety. See common-mistakes § 22 and lessons § 14.
29. **logicalModelFilterNotInWhere** — HANA `logicalModel` `<filter>` elements (post-aggregation, HAVING-equivalent) are NOT translated as CDS `WHERE`. Only `AggregationView`/`ProjectionView`/`JoinView` filters become `WHERE`. See hdbcalculationview § 4.4 and lessons § 13.

### 2.10 Warning Severity Reference

| Code | Severity | Trigger |
|------|----------|---------|
| `CURRENCY_CONVERSION` | high | Custom currency conversion tables |
| `EMIT_IN_AMDP` | medium | Functions computed in AMDP SQLScript |
| `UNSUPPORTED_FUNCTION` | high | Functions not available in CDS or AMDP |
| `GROUP_BY_MISMATCH` | high | Missing columns in GROUP BY |
| `REQUIRES_REVIEW` | high | Logic excluded from CDS, needs architect review |
| `MANUAL_MULTI_VALUE` | medium | Multi-value parameter pattern |
| `PARAMETER_PROPAGATION` | medium | Parameter not passed through chain |
| `SOURCE_NAME_RESOLUTION` | low | Table name suffix stripped |
| `EMIT_WITH_REVIEW` | low | TO_NVARCHAR / TO_DATE mapped to `cast` |
| `CLIENT_FIELD_UNKNOWN` | medium | Client field name could not be verified |
| `SCHEMA_UNKNOWN` | medium | Synonym has no suffix and no `.hdbsynonym` provided |
| `SCHEMA_NON_STANDARD` | medium | Synonym schema not `SAP<SFX>_R` |
| `REPLICATION_NOT_DELTA_CAPABLE` | high | Replication-ready view lacks delta-capable annotations / fields |
| `REPLICATION_LOSSY_PROJECTION` | medium | Replication view drops a key or audit field |
| `DIVISION_ZERO_GUARD_MISSING` | high | `division()` in an analytics-consumed view without `CASE WHEN denom = 0` guard (HANA AttributeEngine will throw SQL 304) |
| `LOGICALMODEL_FILTER_AS_WHERE` | high | HANA `logicalModel` `<filter>` (post-aggregation) translated as CDS `WHERE` — silently drops cancelling-row groups |

### 2.11 Output Constraints — Files NEVER Generated

- `.env`, `.env.example`, connection templates
- ADT / gCTS deployment scripts
- Transport request files
- Credential or authentication files

---

## 3. Calc-View Translation Specifics

These rules apply only when the capability is `translate-calculation-view`.

### 3.1 Translation Pipeline

1. **Analyze** — `analyze-dependencies` builds the node graph and topological order.
2. **Translate** — `translate-calculation-view` designs the CDS view stack,
   classifies formulas, and produces the migration plan.
3. **Generate** — `generate-cds-view` emits `.cds.ddl` files and documentation.

### 3.2 Source-Name Resolution

When a HANA data source name contains `_X[0-9A-Z]+` (e.g., `ACDOCA_X40`):
- Strip the suffix to get the base table name: `ACDOCA`.
- Derive the HANA schema from the suffix (see § 3.3).
- Document the resolution in the migration plan.
- Emit `SOURCE_NAME_RESOLUTION` (low).

### 3.3 Schema Derivation from Synonym Suffix

The pattern is `_<SFX>` → schema `SAP<SFX>_R`.

| Synonym Suffix | Schema |
|---|---|
| `_X40` | `SAPX40_R` |
| `_X08` | `SAPX08_R` |
| `_SX0` | `SAPSX0_R` |
| `_X45` | `SAPX45_R` |

General rule: characters after `_`, prepend `SAP`, append `_R`.

### 3.4 Schema Resolution from `.hdbsynonym` Files

```json
"LFB1": { "target": { "object": "LFB1", "schema": "SAPX40_R" } }
```

- If a synonym has **no suffix**, look up the schema in the `.hdbsynonym` file.
- If schema follows `SAP<SFX>_R`, reverse-derive the suffix and use it in
  artifact names (`SAPX40_R` → `_X40` → `ZTF_LFB1_X40`).
- If schema is non-standard (e.g., `MIGADP`, `BW4_XSA`) → emit
  `SCHEMA_NON_STANDARD`.
- The `"object"` field gives the real table name (may differ from synonym).
- No synonym file + no suffix → emit `SCHEMA_UNKNOWN`.

### 3.5 Shared Artifact De-duplication (Batch Translations)

When processing **multiple calculation views** referencing the **same raw
table**, reuse existing TF/AMDP/BV — never duplicate.

- Each raw table gets exactly ONE `ZTF_` + `ZCL_` + `ZBV_` triple
  across the **entire project**.
- Before generating, check the `tmp/` output directory for existing artifacts.
- If a new consumer needs additional fields, **update** the existing
  artifacts (field additions are safe; removals/type changes are not).
- Maintain an in-memory **Shared Artifact Registry** (table synonym, schema,
  fields, consumers, file location) and an **SQL View Name Registry** to
  prevent collisions.

### 3.6 Documentation Per Calculation View

Produce one `<CalcViewId>_Documentation.md` containing:

- 1–2 sentence `businessPurpose` description
- Mermaid data-flow diagram (no `\n` in labels — use separate lines)
- Source-name resolution table
- Parameters mapping table
- Generated files table
- **Architect Review** section consolidating ALL items needing manual work
- Activation order list
- Migration checklist

The **Architect Review** is the single place for warnings/issues — do NOT
scatter them across other sections.

### 3.7 Project-Level Documentation (Batch)

After processing **all** calculation views in a batch, generate
`tmp/PROJECT_Migration_Documentation.md` with the following sections:

1. Executive Summary (counts of TF / AMDP / BV / CV / OV / doc-only)
2. Architecture Overview (4-layer model + hard rules)
3. Overall Data Flow (single mermaid grouped by layer)
4. Activation Order — phased:
   - Phase 1: All CDS table functions
   - Phase 2: All AMDP classes (depend on Phase 1 via `FOR TABLE FUNCTION`)
   - Phase 3: All base views
   - Phase 4: Composite views (ordered by inter-CV deps)
   - Phase 5+: Consumption views in dependency tiers
5. Shared Artifacts Registry (entities consumed by multiple views)
6. SQL View Name Registry (collision check)
7. Schema Mapping (synonym suffix → schema → tables)
8. Consolidated Architect Review (by category)
9. Documentation-Only Views (with blocking reasons)
10. Generated Files Inventory (HANA source → generated CDS)
11. Recommended Implementation Sequence
12. Migration Checklist (with checkboxes)

### 3.8 Backwards-Compatibility Hints

| Hint | Effect |
|------|--------|
| `hints.forceSuffix=true` | Keep original suffixed table names |
| `hints.generateValueHelp=true` | Generate value-help views per parameter |

### 3.9 Output Layout (Calc-View)

```
tmp/<CalcViewId>/
  ZTF_<TABLE>_<SUFFIX>.cds.ddl
  ZCL_<TABLE>_<SUFFIX>.abap
  ZBV_<TABLE>_<SUFFIX>.cds.ddl
  ZCV_<NAME>.cds.ddl
  ZOV_<NAME>.cds.ddl
  <CalcViewId>_Documentation.md
```

---

## 4. Authoring Specifics (`author-cds-view`)

When the user provides a spec or table list (no HANA source):

- Build the same 4-layer ZTF/ZBV/ZCV/ZOV stack.
- For pure-S/4HANA scenarios with no cross-schema requirement, ZTF/ZCL may
  be omitted; ZBV selects directly from the SAP table. The skill records
  the chosen mode in the documentation.
- Place generated files under `tmp/<ViewName>/`.
- Always emit a `<ViewName>_Documentation.md` with purpose, mermaid diagram,
  parameters, and an Activation Order list.

---

## 5. Review Specifics (`review-cds-view`)

- Run all applicable items from § 2.9 against the input.
- Output a Markdown report listing each finding with: file, line, severity,
  rule id (e.g., `noHanaTypes`), explanation, suggested fix.
- If the user asks for fixes, emit corrected `.cds.ddl` / `.abap` files
  side-by-side; never overwrite the original without confirmation.

---

## 6. Refactor Specifics (`refactor-cds-view`)

- Decompose monolithic views into ZBV/ZCV/ZOV.
- Extract parameters when filters are hard-coded.
- Preserve semantics: every output field of the original must be reachable
  in the refactored stack with the same type and length.
- Produce a "before / after" mapping table in the documentation.

---

## 7. Explain Specifics (`explain-cds-view`)

- Read-only. Never emit DDL.
- Output: business purpose, source list, join graph (mermaid), parameters,
  field lineage table (output field → expression → source field), known
  caveats from § 2.9.

---

## 8. DDIC / SE11 Migration Specifics (`migrate-ddic-view`)

- Treat the DDIC view's base table list as the data sources.
- Generate ZTF/ZBV per table, then a single ZCV/ZOV reproducing the DDIC
  joins and field selection.
- Field types come from the DDIC dictionary; map to `abap.*` exactly.

---

## 9. AMDP / SQLScript Translation Specifics (`translate-amdp`)

- If the SQLScript can be expressed as a single SELECT, target a CDS view
  (preferred) or a CDS table function.
- Procedural constructs (loops, IF, declared tables, dynamic SQL) → emit
  `REQUIRES_REVIEW` (high) and document them; do NOT silently drop them.

---

## 10. Replication and Data-Extraction Specifics

There are **two distinct capabilities** for views that feed external
consumers (ABAP Pipeline Engine, SAP Data Intelligence, SAP Datasphere).
They share the same structural shape but emit different `@Analytics`
blocks. Pick one per request — they are mutually exclusive.

### 10.1 CDC Replication (`generate-replication-cds`)

Use when the user wants **incremental delta** via the S/4HANA CDS-based
extraction framework (CDC). Authoritative rules:
[`replication-cds.instructions.md`](./instructions/replication-cds.instructions.md).

### 10.2 Full-Load Data Extraction (`generate-data-extraction-cds`)

Use when the user wants a **periodic full-load** view (no CDC, no delta) for
SAP DI / Datasphere data-lake loads. Authoritative rules:
[`data-extraction-cds.instructions.md`](./instructions/data-extraction-cds.instructions.md).

### 10.3 Shared Constraints

Both capabilities follow the same pattern and overrides:

- **Pattern**: a single `ZBV_I_<NAME>` view that is a **1:1 projection of
  exactly one SAP table**. No `ZTF`/`ZCL`/`ZCV`/`ZOV`. No joins, no
  parameters, no aggregation, no `where`.
- **Universal-rule overrides** (apply ONLY to these views):
  - Field aliases use **VDM CamelCase** (e.g., `MaterialNumber`), not
    ALL CAPS. Source-side column references stay lowercase.
  - `@AccessControl.authorizationCheck: #CHECK` — not `#NOT_REQUIRED`.
  - View prefix is `ZBV_I_<NAME>`; `<NAME>` is a semantic business name,
    never the technical table name. SQL view name is `ZBVI<NAME>`.
- **SE11 metadata is mandatory** — the agent must always ask the user to
  paste the SE11 field list before generating any DDL. There is no
  known-table fast path.
- Output: a single `ZBV_I_<NAME>.cds.ddl` under `tmp/<NAME>/`. Documentation
  is generated **only when the user explicitly requests it**.

### 10.4 CDC vs Full-Load — How to Choose

If the user does not specify, ask once:

> *Should the extraction be delta-capable (CDC/incremental) or full-load only?*

| User says… | Use… |
|---|---|
| "replication", "CDC", "delta", "incremental", "replication flow" | `generate-replication-cds` |
| "full load", "data extraction", "data lake", "periodic", "initial load" | `generate-data-extraction-cds` |
| Standard SAP table enrolled in extraction framework | `generate-replication-cds` |
| Custom Z-table or non-enrolled table | `generate-data-extraction-cds` |

---

## 11. Reply Format

- Brief and actionable. Reference generated files using workspace-relative
  Markdown links.
- Show full DDL only when explicitly requested.
- Summarise warnings with code + severity.
- For multi-file work, end with a generated-files table and an activation order.
