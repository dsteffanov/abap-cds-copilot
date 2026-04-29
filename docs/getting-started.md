# Getting Started

## Prerequisites

- VS Code (or VS Code Insiders) with the GitHub Copilot extension
- A GitHub Copilot subscription that supports custom agents and skills
- Inputs: any combination of
  - `.hdbcalculationview`, `.hdbfunction`, `.hdbsynonym`
  - existing `.cds.ddl` / `.abap`
  - DDIC / SE11 view definition
  - AMDP / SQLScript snippets
  - SE11 field-list paste (for replication / extraction views)
  - or just a written specification

## Install

```powershell
git clone https://github.com/dsteffanov/abap-cds-copilot.git
cd abap-cds-copilot
code .
```

VS Code automatically picks up `.github/agents/abap-cds-copilot.agent.md` and
the agent appears in the Copilot Chat picker.

## Pick a Capability

The agent auto-routes by intent + input. If you want to be explicit, mention
the capability name in the prompt.

| Capability | Example prompt |
|---|---|
| Translate calc-view | *"Translate this calculation view to CDS."* (attach `.hdbcalculationview`) |
| Author | *"Create a CDS view that returns open POs from EKKO + EKPO with vendor info from LFA1."* |
| Review | *"Review this view for v7.51 syntax issues."* (attach `.cds.ddl`) |
| Refactor | *"Split this monolith into ZBV/ZCV/ZOV and extract `BUKRS` as a parameter."* |
| Explain | *"What does this view do, and what's the lineage of `NETWR`?"* |
| Migrate DDIC | *"Migrate SE11 view `V_T001` to CDS."* |
| Translate AMDP | *"Translate this AMDP method to a CDS table function."* |
| Replication (CDC) | *"Generate a replication CDS view for table `KEKO`."* |
| Full-load extraction | *"Generate a full-load extraction CDS view for table `ZCO_PRODUCT`."* |

## Workflow

1. Open the workspace in VS Code, switch to the `abap-cds-copilot` agent.
2. Attach the relevant input file(s) and describe the goal.
3. The agent reads the universal core + the matching skill + the relevant
   instruction files, then plans, generates, and validates.
4. Outputs land under `tmp/<Name>/` along with a Markdown documentation file
   (when applicable).
5. Open the `.cds.ddl` / `.abap` files in ABAP Development Tools, review,
   adjust as needed, and activate in the order listed in the documentation.

## Output Anatomy

A typical "authoring" output folder looks like this (translation, author,
DDIC migration, AMDP translation, refactor):

```
tmp/<Name>/
  ZTF_<TABLE>.cds.ddl              -- CDS table function (cross-schema only)
  ZCL_<TABLE>.abap                 -- AMDP class implementing the TF
  ZBV_<TABLE>.cds.ddl              -- 1:1 base view
  ZCV_<NAME>.cds.ddl               -- composite view (joins)
  ZOV_<NAME>.cds.ddl               -- consumption view (final shape)
  <Name>_Documentation.md          -- purpose, mermaid, params, fields, activation order
```

A "replication" or "full-load extraction" output folder is much smaller:

```
tmp/<Name>/
  ZBV_I_<Name>.cds.ddl             -- the single 1:1 view
```

(A `_Replication_Contract.md` or `_Extraction_Contract.md` is generated only
when you explicitly ask for documentation.)

## What the Agent Does NOT Do

- Deploy to S/4HANA or any remote system. Use [abapGit](https://abapgit.org)
  separately to push generated objects into your system.
- Generate transport requests or gCTS scripts.
- Create credentials, connection profiles, or `.env` files.
- Auto-translate procedural SQLScript (loops, dynamic SQL, exceptions).
- Implement custom currency-conversion logic.
- Invent SE11 metadata for unknown tables — it always asks the user.

These are always documented for architect review or asked back to the user.
