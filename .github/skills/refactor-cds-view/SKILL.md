---
name: refactor-cds-view
description: 'Refactor existing ABAP CDS views: split a monolith into ZTF/ZBV/ZCV/ZOV, extract parameters, factor out joins, normalize naming. Preserves output semantics. Use when the user asks to restructure, split, or extract from an existing CDS view.'
---

# Skill: refactor-cds-view

Restructure an existing CDS view (or a small set of related views) into the
canonical 4-layer architecture without changing its observable output.

---

## Prerequisites

1. `.github/copilot-instructions.md` — § 2 Universal Core, § 6 Refactor specifics
2. `.github/instructions/cds-views.instructions.md`
3. `.github/instructions/table-functions.instructions.md`
4. `.github/skills/generate-cds-view/SKILL.md`

---

## Inputs

- One or more `.cds.ddl` files (the "before" state)
- Optional `.abap` AMDP files
- A goal: split / extract parameters / add layer / merge / normalize names

---

## Pipeline

### Phase 1 — Capture the Contract

Build a "contract" for every input view:

- Output field list with type, length, key flag, semantics.
- Parameter list with types and default behaviour.
- WHERE / GROUP BY conditions.
- Implicit invariants (e.g., distinctness, sort order).

This contract is the **invariant** — the refactor must preserve it.

### Phase 2 — Diagnose

Identify the architectural smells:

| Smell | Refactor |
|---|---|
| Joins inside AMDP | Move joins to a new `ZCV_`; AMDP becomes single-table. |
| `ZBV_` joins multiple sources | Split into per-table `ZBV_` + `ZCV_` join. |
| Aggregation in `ZBV_` / `ZCV_` | Move aggregation to a new `ZOV_`. |
| Hard-coded filter values | Extract `with parameters`. |
| Mixed business logic in one view | Split by responsibility (lookup vs fact vs aggregation). |
| Final output uses `ZBV_` prefix | Rename to `ZOV_` or `ZCV_`. |
| Missing client / key fields | Add to `ZTF_`/`ZBV_`. |

### Phase 3 — Plan

Produce a "before / after" mapping table:

| Before (entity) | After (entities) | Migration step |
|---|---|---|

Highlight any breaking changes (entity renames, parameter additions). Ask
the user to confirm renames before generating.

### Phase 4 — Generate

Hand off to `generate-cds-view`. Output goes under `tmp/<RefactorTarget>/`
with a `_Refactor_Documentation.md` that contains:

- Before / after mapping
- Mermaid diagrams (before and after)
- Field-level invariance proof (every original output field reachable in the
  new stack with same type/length)
- Activation order
- Migration checklist (deactivate old, activate new, rebind consumers)

### Phase 5 — Validate

- Run § 2.9 checks against the new files.
- Confirm every output field of the original contract is present and
  identically typed in the topmost new view.

---

## Constraints

- Never remove or rename a field unless the user explicitly approves it.
- Never widen / narrow a column type silently.
- Never change parameter semantics (type, name) without confirmation.
- Output is always **side-by-side** (`tmp/<RefactorTarget>/`); the original
  files are not modified.
