---
name: explain-cds-view
description: 'Read-only explanation of an ABAP CDS view: business purpose, sources, joins, parameters, field lineage, and known caveats. Never emits DDL. Use when the user asks "what does this view do" or "summarise this CDS".'
---

# Skill: explain-cds-view

Produce a human-readable explanation of one or more CDS views. Read-only —
no DDL is generated.

---

## Prerequisites

1. `.github/copilot-instructions.md` — § 2.4 syntax knowledge, § 7 Explain specifics
2. `.github/instructions/cds-views.instructions.md`

---

## Inputs

- One or more `.cds.ddl` files
- Optional `.abap` AMDP class files
- Optional question scope (e.g., "explain only the joins")

---

## Output

A single Markdown report with these sections:

1. **Business Purpose** — 1–3 sentences inferred from labels, annotations,
   field semantics, and naming. Be explicit when this is an inference.
2. **Source List** — table of every direct source (`ZTF_`/`ZBV_`/raw table)
   with its layer.
3. **Join Graph** — Mermaid `flowchart` showing each source as a node with
   join type and `on` keys on the edges.
4. **Parameters** — table of every parameter, type, where it is used.
5. **Field Lineage** — table mapping each output field to:
   - Source field(s)
   - Expression / transformation
   - Type and length
   - Semantic annotation (currency, quantity, key)
6. **Filters & Aggregation** — `WHERE` and `GROUP BY` summary in plain English.
7. **Caveats** — any rule violations from § 2.9 that would prevent
   activation, plus replication / extraction implications.
8. **Layer Verdict** — one of: `ZTF` / `ZBV` / `ZCV` / `ZOV` / `unknown`,
   with justification.

---

## Constraints

- **Read-only.** Do not emit `.cds.ddl` or `.abap`.
- Do not invent business meaning. When the source is silent, say so.
- Mermaid labels must not contain `\n`.
- For chains of views, follow `select from` references when those files are
  available in the workspace; otherwise note the missing dependency.

---

## Reply Format

- Brief inline summary (3–5 lines).
- Link to the generated report file (`tmp/<view>_Explanation.md`).
