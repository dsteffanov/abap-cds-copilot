---
name: review-cds-view
description: 'Review and lint existing ABAP CDS DDL and AMDP classes against the universal validation checklist. Reports findings with severity, rule id, and suggested fix. Optionally emits corrected files. Use when the user asks to check, fix, or lint existing CDS.'
---

# Skill: review-cds-view

Lint one or more existing `.cds.ddl` / `.abap` files against the universal
ABAP CDS rules. Produce a structured report and, on request, corrected files.

---

## Prerequisites

1. `.github/copilot-instructions.md` — § 2.4 critical syntax, § 2.9 checklist, § 2.10 warnings
2. `.github/instructions/cds-views.instructions.md`
3. `.github/instructions/common-mistakes.instructions.md`
4. `.github/instructions/table-functions.instructions.md` (when reviewing TF/AMDP)

---

## Inputs

- One or more `.cds.ddl` files
- Optional `.abap` AMDP class files
- Optional user instruction: "fix" / "report only" / "explain findings"

If the user does not say, default to **report only** and offer fixes at the end.

---

## Review Procedure

### Step 1 — Parse

For each file:

- Identify the layer (ZTF / ZCL / ZBV / ZCV / ZOV) by prefix.
- Extract: annotations, parameters, source list, join graph, SELECT list,
  WHERE / GROUP BY / HAVING.

### Step 2 — Run Checks

Run every rule from § 2.9 of the agent instructions that applies to the
identified layer. For replication-flagged views (`@Analytics.dataExtraction.enabled`),
also run the checks in `replication-cds.instructions.md` § 7.

For each finding, capture:

| Field | Description |
|---|---|
| `file` | Workspace-relative path |
| `line` | 1-based line number (best estimate) |
| `severity` | low / medium / high |
| `rule` | Rule id from § 2.9 (e.g., `noHanaTypes`) |
| `message` | What is wrong |
| `suggestion` | Concrete fix (snippet) |

### Step 3 — Report

Emit `tmp/<input-basename>_Review.md`:

- Summary table: total findings by severity.
- Findings table sorted by file then severity (high first).
- "Quick wins" section listing low-effort fixes.
- "Architect Review" section for findings that need human judgement (custom
  currency conversion, procedural logic, multi-value parameters, etc.).

### Step 4 — Optional Fix

If the user asks for fixes:

- Emit corrected files alongside originals as `<original>.fixed.cds.ddl` /
  `.fixed.abap` under `tmp/<input-basename>/`.
- **Never overwrite the original.** Always produce a side-by-side artifact.
- For each fix applied, add a comment line above the change:
  `-- Auto-fix: <rule>` (single line, not removed at activation).

---

## Constraints

- Read-only against the source files.
- Do not invent fields or rename entities without explicit user confirmation.
- If a finding requires architectural change (e.g., move a join out of an
  AMDP), do NOT auto-fix — record it for `refactor-cds-view`.

---

## Reply Format

End the response with:

- File-by-file finding count
- Highest-severity issues (top 5)
- Pointer to the `*_Review.md` file
- Offer to refactor or generate fixes
