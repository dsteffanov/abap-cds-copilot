# abap-cds-copilot

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![ABAP](https://img.shields.io/badge/ABAP-7.51%2B-blue.svg)](https://help.sap.com/docs/abap-cloud)
[![SAP](https://img.shields.io/badge/SAP-S%2F4HANA-0FAAFF.svg)](https://www.sap.com/products/erp/s4hana.html)
[![VS Code](https://img.shields.io/badge/VS%20Code-Copilot%20Custom%20Agent-007ACC.svg)](https://code.visualstudio.com/)

A custom **VS Code GitHub Copilot agent** that acts as a universal ABAP CDS
companion for **SAP S/4HANA (7.51+)**. It authors, reviews, refactors,
explains, and translates ABAP CDS views from a variety of SAP HANA / DDIC /
AMDP inputs, and generates replication / extraction views for SAP Data
Intelligence and SAP Datasphere.

The agent ships as a set of customisation files under `.github/`
(`copilot-instructions.md`, `agents/*.agent.md`, `instructions/*.md`,
`skills/*/SKILL.md`). Drop the repo into VS Code with GitHub Copilot
enabled and the agent appears in the chat picker.

---

## Capabilities

| # | Capability | Trigger |
|---|---|---|
| 1 | Translate SAP HANA calculation view | `.hdbcalculationview` (+ optional `.hdbfunction`, `.hdbsynonym`) |
| 2 | Author new CDS view | Spec / table list / "create a CDS view…" |
| 3 | Review / lint CDS | Existing `.cds.ddl`, "check / fix / lint" |
| 4 | Refactor CDS | Existing CDS, "split / restructure / extract params" |
| 5 | Explain CDS | "What does this view do" |
| 6 | Migrate DDIC / SE11 view | Classic DDIC view source |
| 7 | Translate AMDP / SQLScript | `.abap` AMDP, `.hdbprocedure`, SQLScript |
| 8 | Generate **CDC replication** CDS | ABAP Pipeline Engine, SAP DI Replication Flows, SAP Datasphere with delta |
| 9 | Generate **full-load extraction** CDS | SAP DI / Datasphere full-load (no CDC) |

All "authoring" capabilities (1–7) share the same 4-layer architecture
(`ZTF_` → `ZBV_` → `ZCV_` → `ZOV_`), the same 7.51 syntax rules, and the
same universal validation checklist. Replication and extraction views (8
and 9) follow a separate flat 1:1 `ZBV_I_<NAME>` contract.

---

## Quick Start

### Prerequisites

- VS Code (or VS Code Insiders) with the GitHub Copilot extension enabled
- A GitHub Copilot subscription that supports custom agents and skills

### Install

```powershell
git clone https://github.com/dsteffanov/abap-cds-copilot.git
cd abap-cds-copilot
code .
```

That's it. VS Code picks up `.github/agents/abap-cds-copilot.agent.md` and
the agent appears in the Copilot Chat picker.

### Use

1. Open the workspace in VS Code.
2. Open Copilot Chat and switch to the **`abap-cds-copilot`** agent.
3. Attach the relevant input file(s) — or just describe what you want.
4. Review the generated files under `tmp/<Name>/`.
5. Push the generated `.cds.ddl` / `.abap` files into your S/4HANA system
   yourself — for example via [abapGit](https://abapgit.org), or by
   manually creating the objects in ABAP Development Tools (ADT).

### Example Prompts

- *"Translate this calculation view to CDS."* (attach `.hdbcalculationview`)
- *"Author a CDS view that returns open AR invoices per customer from BSID and KNA1."*
- *"Review this CDS view."* (attach `.cds.ddl`)
- *"Split this monolithic view into ZBV/ZCV/ZOV and extract `BUKRS` as a parameter."*
- *"What does this view do, and what's the lineage of `NETWR`?"*
- *"Migrate SE11 view `V_T001` to CDS."*
- *"Generate a replication CDS view for table `KEKO`."* (CDC)
- *"Generate a full-load extraction CDS view for table `ZCO_PRODUCT`."* (no CDC)

---

## Project Structure

```
.github/
  agents/abap-cds-copilot.agent.md     -- agent definition
  copilot-instructions.md              -- universal core + capability sections
  instructions/
    cds-views.instructions.md          -- ABAP CDS DDL syntax (authoritative)
    common-mistakes.instructions.md    -- pre-flight checklist
    table-functions.instructions.md    -- TF/AMDP rules
    hdbcalculationview.instructions.md -- calc-view parsing
    hdbfunction.instructions.md        -- HANA function handling
    replication-cds.instructions.md    -- CDC replication views
    data-extraction-cds.instructions.md-- full-load extraction views
  skills/
    analyze-dependencies/SKILL.md      -- dependency graph (shared)
    generate-cds-view/SKILL.md         -- DDL emission + validation (shared)
    translate-calculation-view/SKILL.md
    author-cds-view/SKILL.md
    review-cds-view/SKILL.md
    refactor-cds-view/SKILL.md
    explain-cds-view/SKILL.md
    migrate-ddic-view/SKILL.md
    translate-amdp/SKILL.md
    generate-replication-cds/SKILL.md
    generate-data-extraction-cds/SKILL.md
docs/
  getting-started.md
  skills-reference.md
LICENSE
README.md
```

The `tmp/` folder (gitignored) is where the agent writes generated files.

---

## Design Decisions

- Targets ABAP CDS **7.51** by default (`define view`,
  `@AbapCatalog.sqlViewName`).
- **`abap.*` types only** — no HANA types except `s_mandt` for client fields.
- **`<>` for not-equal**, never `!=`.
- **Curly braces** `{ }` around all SELECT lists.
- **`$parameters.P_NAME`** for CDS-to-CDS parameter passing.
- **ALL field and entity names in UPPER CASE** — except for replication and
  extraction views, which use VDM CamelCase aliases.
- **Joins live in `ZCV_` / `ZOV_` only** — never in AMDP or `ZBV_`.
- **SE11 metadata is mandatory** for replication / extraction views; the
  agent never invents fields.

---

## Limitations

- HANA window functions, `DAYNAME`, `LAST_DAY` etc. → flagged for AMDP
  computation (`emit_in_amdp`).
- Procedural SQLScript (loops, dynamic SQL, exceptions) → flagged
  `REQUIRES_REVIEW` (high), never auto-translated.
- Custom currency conversion tables → flagged for architect review.
- 7.55+ specific syntax (`define view entity`,
  `delta.changeDataCapture` newer variants) → noted in documentation only.
- **The agent does not connect to S/4HANA.** It produces files; deployment
  is on you. [abapGit](https://abapgit.org) is the recommended path.

---

## Contributing

PRs welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the workflow.
Bug reports and capability requests via GitHub Issues.

The instruction and skill files are plain Markdown. To extend the agent:

1. Add or update a file under `.github/instructions/` or
   `.github/skills/<skill-name>/SKILL.md`.
2. Reference it from `.github/copilot-instructions.md` and from the agent
   definition if appropriate.
3. Test by switching to the agent in Copilot Chat and running through the
   relevant capability.

---

## License

[MIT](LICENSE) © 2025–present Denis Stefanov

---

## Acknowledgements

Built on top of the official ABAP CDS DDL specification for SAP NetWeaver
7.51+ and the SAP VDM annotation conventions documented in
[help.sap.com](https://help.sap.com/). All trademarks belong to their
respective owners. This project is **not affiliated with or endorsed by SAP SE**.
