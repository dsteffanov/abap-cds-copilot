---
name: author-cds-view
description: 'Author new ABAP CDS views from a natural-language spec or a list of tables/fields. Produces layered ZTF/ZBV/ZCV/ZOV stack with v7.51 syntax for S/4HANA. Use when the user describes a view they want built (no HANA calc-view source).'
---

# Skill: author-cds-view

Build a fresh ABAP CDS view stack from a spec, a list of tables, or a
question like "create a CDS view that returns open invoices per customer".

---

## Prerequisites

Read in this order before designing or generating:

1. `.github/copilot-instructions.md` — § 2 Universal Core
2. `.github/instructions/cds-views.instructions.md` — DDL syntax
3. `.github/instructions/table-functions.instructions.md` — TF/AMDP rules
4. `.github/instructions/common-mistakes.instructions.md` — pitfalls
5. `.github/skills/generate-cds-view/SKILL.md` — DDL emission

---

## Inputs

The user typically provides one or more of:

- A free-text business requirement
- A list of source tables (with or without fields)
- A target field list with semantics (currency, quantity, key)
- Filtering / parameter requirements
- Aggregation requirements

If any of (sources, output fields) is missing, ask **one** clarifying
question, then proceed.

---

## Pipeline

### Phase 1 — Discover Sources

For each named table:

- Identify the SAP table (BKPF, KNA1, etc.) or accept the user-supplied name.
- Determine the client field (`MANDT`/`RCLNT`/`CLIENT`) and key fields.
- Decide cross-schema mode:
  - **Cross-schema mode** (default for HANA-native data products): generate
    `ZTF_` + `ZCL_` + `ZBV_`. Schema must be supplied by the user.
  - **Local mode** (pure S/4HANA): skip TF/AMDP; `ZBV_` selects directly from
    the SAP table.
- Record the chosen mode in the documentation.

### Phase 2 — Design the Stack

Apply the universal layering from § 2.1 of the agent instructions.

- Single source → `ZBV_` only (and `ZOV_` if the user wants a clean public
  surface or aggregation).
- Multiple sources → `ZBV_` per source + one `ZCV_` per join cluster +
  one `ZOV_` for the final shape.
- Aggregation lives in `ZOV_`.
- Parameters live on the lowest layer that needs them and propagate upward
  via `$parameters.P_NAME`.

### Phase 3 — Field Mapping

Build a mapping table:

| Output field | Source | Expression | Type | Key? | Semantic |
|---|---|---|---|---|---|

Resolve every output field to a source. Flag any field that cannot be
resolved as `REQUIRES_REVIEW` (high) and ask the user.

### Phase 4 — Generate

Hand off to `generate-cds-view` with the design, field map, parameters, and
join graph.

### Phase 5 — Document

Emit `tmp/<ViewName>/<ViewName>_Documentation.md`:

- Business purpose (1–2 sentences)
- Mermaid data-flow diagram
- Source tables + cross-schema mode
- Parameters table
- Field mapping table
- Generated files list
- Activation order

---

## Output Layout

```
tmp/<ViewName>/
  ZTF_<TABLE>.cds.ddl        (cross-schema mode only)
  ZCL_<TABLE>.abap           (cross-schema mode only)
  ZBV_<TABLE>.cds.ddl
  ZCV_<NAME>.cds.ddl         (if joins)
  ZOV_<NAME>.cds.ddl         (if aggregation / public surface)
  <ViewName>_Documentation.md
```

---

## Exit Conditions

- All output fields resolved or flagged.
- All universal validation checks (§ 2.9) pass.
- Activation order documented.
