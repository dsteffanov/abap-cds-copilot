---
name: translate-amdp
description: 'Translate AMDP procedures / functions or raw HANA SQLScript into ABAP CDS views or CDS table functions for S/4HANA. Flags procedural constructs that cannot be expressed declaratively. Use when the input is .abap AMDP or .hdbprocedure / SQLScript.'
---

# Skill: translate-amdp

Translate an AMDP method body (or raw SQLScript) into the most appropriate
declarative CDS artifact.

---

## Prerequisites

1. `.github/copilot-instructions.md` — § 2 Universal Core, § 9 AMDP specifics
2. `.github/instructions/cds-views.instructions.md`
3. `.github/instructions/table-functions.instructions.md`

---

## Inputs

- An AMDP class / method (`.abap`)
- A `.hdbprocedure` or raw SQLScript snippet
- Optional context: which tables exist, what the consumer expects

---

## Decision Tree

```
Is the body a single SELECT with optional joins/aggregation?
├── YES → translate to a CDS view (preferred)
│         └── If cross-schema → keep AMDP layer (ZTF/ZCL) + new ZBV/ZCV/ZOV
│         └── If local → ZBV/ZCV/ZOV directly
│
├── NO, but body is a single SELECT plus computed columns using HANA-only
│   functions (DAYNAME, ROW_NUMBER, etc.)
│         → translate to a CDS table function + AMDP wrapper
│            (this is the standard ZTF/ZCL pattern)
│
└── NO — body has loops, declared tables, dynamic SQL, IF/CASE branching
        on procedural variables, exception handling, COMMIT/ROLLBACK
         → emit REQUIRES_REVIEW (high) and DO NOT auto-translate.
            Document each construct in the Architect Review.
```

---

## Pipeline

### Phase 1 — Classify

For each statement in the AMDP/SQLScript:

| Construct | Action |
|---|---|
| `SELECT … FROM <table>` | Translate to ZBV/ZCV |
| `SELECT … FROM <table> JOIN …` | Translate to ZCV (joins live in CDS) |
| `SELECT … aggregation` | Translate to ZOV with `GROUP BY` |
| `DAYNAME / ROW_NUMBER / RANK / LAG / LEAD / LAST_DAY` | `emit_in_amdp` → keep in AMDP, add column to ZTF |
| `IF / FOR / WHILE / DECLARE TABLE` | `REQUIRES_REVIEW` (high) |
| Dynamic SQL (`EXEC IMMEDIATE`) | `REQUIRES_REVIEW` (high) |
| Exception handling | `REQUIRES_REVIEW` (high) |
| Multiple result sets | `REQUIRES_REVIEW` (high) — split into multiple CDS views |

### Phase 2 — Design

Apply the universal layering. For window functions and HANA-only functions,
keep them in the AMDP layer and expose through a `ZTF_`/`ZBV_` pair.

### Phase 3 — Generate

Hand off to `generate-cds-view`. Output goes to `tmp/<MethodName>/`.

### Phase 4 — Document

Emit `tmp/<MethodName>/<MethodName>_AMDP_Translation.md`:

- Original method signature
- Statement-by-statement classification table
- New CDS stack overview
- List of constructs flagged `REQUIRES_REVIEW`
- Activation order

---

## Constraints

- Never silently drop procedural logic. Always classify and document it.
- Never invent business rules to fill in branches that cannot be translated.
- AMDP methods called from other AMDP methods (procedural fan-out) → all
  callers also need translation; emit `REQUIRES_REVIEW`.
