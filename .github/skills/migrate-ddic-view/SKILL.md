---
name: migrate-ddic-view
description: 'Migrate classic DDIC / SE11 views (database views, projection views, maintenance views) to layered ABAP CDS for S/4HANA. Use when the source is a SE11 view definition or DDIC export.'
---

# Skill: migrate-ddic-view

Translate a classic DDIC / SE11 view into a layered CDS stack
(ZTF/ZBV/ZCV/ZOV) on S/4HANA 7.51+.

---

## Prerequisites

1. `.github/copilot-instructions.md` — § 2 Universal Core, § 8 DDIC migration
2. `.github/instructions/cds-views.instructions.md`
3. `.github/instructions/table-functions.instructions.md`
4. `.github/skills/generate-cds-view/SKILL.md`

---

## Inputs

A DDIC view definition. Acceptable forms:

- SE11 export text (header + base tables + join conditions + view fields)
- A typed description of the view (base tables, join conditions, field list)
- A screenshot or pasted table of view fields (best effort)

If essential pieces are missing (base tables, join conditions, field types),
ask **one** clarifying question, then proceed with explicit assumptions.

---

## Pipeline

### Phase 1 — Parse

Extract:

- View name and short description.
- Base tables (with their key fields).
- Join conditions (foreign-key / direct).
- View fields with: source table, source field, type/length, key flag.
- Selection conditions (`WHERE`-equivalent).

DDIC view types map as follows:

| DDIC view type | CDS target |
|---|---|
| Database view | `ZCV_` (joins) or `ZBV_` (single table) + `ZOV_` |
| Projection view | `ZBV_` selecting subset of fields |
| Help view (search help) | `ZOV_` with value-help annotations (deferred — emit `REQUIRES_REVIEW`) |
| Maintenance view | Out of scope — emit `REQUIRES_REVIEW` (high) |

### Phase 2 — Design

- Generate one `ZTF_` + `ZCL_` + `ZBV_` per base table (cross-schema mode)
  or skip TF/AMDP for local mode (default for DDIC migrations).
- Generate `ZCV_` if the DDIC view joins more than one table.
- Generate `ZOV_` exposing the same field list and order as the DDIC view.

### Phase 3 — Field Type Mapping

Map every DDIC type to `abap.*`:

| DDIC | CDS |
|---|---|
| `CHAR n` | `abap.char(n)` |
| `NUMC n` | `abap.numc(n)` |
| `DATS` | `abap.dats` |
| `TIMS` | `abap.tims` |
| `INT1`/`INT2`/`INT4`/`INT8` | `abap.int1`/`int2`/`int4`/`int8` |
| `DEC p,s` | `abap.dec(p,s)` |
| `CURR p,s` | `abap.curr(p,s)` (pair with `@Semantics.amount`) |
| `QUAN p,s` | `abap.quan(p,s)` (pair with `@Semantics.quantity`) |
| `CUKY` / `UNIT` | `abap.cuky(5)` / `abap.unit(3)` |
| `CLNT` | `s_mandt` (table function only); otherwise inherit |

### Phase 4 — Generate & Document

Hand off to `generate-cds-view`. Document under
`tmp/<DDICViewName>/<DDICViewName>_Migration.md`:

- Source DDIC view header
- Base tables and join conditions
- Field mapping table (DDIC field → CDS field, type before/after)
- Mermaid diagram
- Activation order
- Migration checklist

---

## Constraints

- Preserve key flag exactly — DDIC keys must remain `key` in CDS.
- Preserve field order in the topmost `ZOV_` so callers see the same shape.
- DDIC selection conditions become CDS `WHERE`. Convert `IN (…)` to `OR` chains.
- Do not auto-migrate maintenance / help views — flag for architect review.
