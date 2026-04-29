# Skills Reference

The agent has two **shared** skills (used by every authoring capability) and
one skill per capability.

---

## Shared

### analyze-dependencies

Builds a dependency graph from any structured input (calc-views, AMDPs,
existing CDS, DDIC views). Emits a topological order so generation phases
can be sequenced correctly.

### generate-cds-view

The single point of DDL emission for the layered authoring skills. Every
authoring capability hands its design off to this skill, which writes
`.cds.ddl` / `.abap` files and runs the universal validation checklist
(§ 2.9 of `copilot-instructions.md`).

> Note: the replication and full-load extraction skills emit their `ZBV_I_`
> file directly and do **not** go through `generate-cds-view`, because their
> annotation contract differs.

---

## Capability Skills

### translate-calculation-view

Translate a `.hdbcalculationview` (with optional `.hdbfunction` /
`.hdbsynonym`) into a layered CDS stack. Resolves table-name suffixes,
derives schemas, classifies formulas (`emit_cds_expr`, `emit_in_amdp`,
`emit_with_review`, `requires_review`), and de-duplicates shared artifacts
across batch translations.

### author-cds-view

Build a fresh CDS stack from a natural-language spec or a list of tables.
Selects cross-schema mode (with `ZTF_`/`ZCL_`) or local mode based on
context. Resolves every output field to a source.

### review-cds-view

Lint existing CDS / AMDP files against the universal validation checklist.
Emits a structured Markdown report and, on request, side-by-side fixed files
(`*.fixed.cds.ddl`).

### refactor-cds-view

Decompose monolithic views, move joins out of AMDPs, extract parameters,
and normalize naming — without changing the observable output contract.
Produces a before/after mapping table.

### explain-cds-view

Read-only summary of a CDS view: business purpose, source list, join graph
(mermaid), parameters, field lineage, and activation caveats. Never emits
DDL.

### migrate-ddic-view

Migrate a classic DDIC / SE11 view into a layered CDS stack. Maps DDIC
types to `abap.*`, preserves keys and field order, flags maintenance and
help views for architect review.

### translate-amdp

Translate an AMDP method or raw SQLScript into the most appropriate
declarative CDS artifact. Procedural constructs (loops, dynamic SQL,
exceptions) are classified `REQUIRES_REVIEW` (high) and documented rather
than dropped.

### generate-replication-cds (CDC)

Generate a flat 1:1 `ZBV_I_<NAME>` view over one SAP table for CDC-based
replication into the ABAP Pipeline Engine, SAP Data Intelligence Replication
Flows, or SAP Datasphere. Always asks for the SE11 field list before
generating. Authoritative rules:
[`replication-cds.instructions.md`](../.github/instructions/replication-cds.instructions.md).

### generate-data-extraction-cds (full-load)

Generate a flat 1:1 `ZBV_I_<NAME>` view over one SAP table for **full-load**
extraction into SAP DI / Datasphere (no CDC, no delta annotations). Same
flat shape as the replication skill, simpler `@Analytics` block. Always asks
for the SE11 field list before generating. Authoritative rules:
[`data-extraction-cds.instructions.md`](../.github/instructions/data-extraction-cds.instructions.md).

If the user does not specify CDC vs full-load, the agent asks once which
mode is wanted before picking one of these two skills.
