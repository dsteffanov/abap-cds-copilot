# Contributing

Thanks for considering a contribution. This repository is a set of static
Markdown files that customise a VS Code GitHub Copilot agent — there is no
build step.

## Ground Rules

- **Do not commit anything from `tmp/`.** That folder is gitignored and is
  reserved for working outputs that may contain customer-specific names,
  table identifiers, or other potentially sensitive data.
- **Do not commit transport exports, `.hdbcalculationview`, `.hdbsynonym`,
  or similar source artefacts** unless they are fully synthetic. The
  `.gitignore` blocks the common extensions; double-check before staging.
- **No system identifiers.** Do not paste host names, system IDs, schema
  names, user IDs, or client numbers from real SAP systems into instruction
  files, skills, or examples. Use generic placeholders (`<TABLE>`, `_X40`,
  `SAP<SFX>_R`).

## Repository Layout

```
.github/
  agents/                  -- agent definition (Copilot Chat picker entry)
  copilot-instructions.md  -- the universal core + capability sections
  instructions/            -- authoritative reference documents (DDL syntax,
                              parsing rules, common mistakes, etc.)
  skills/<name>/SKILL.md   -- one skill per capability + shared skills
docs/                      -- user-facing documentation
README.md
LICENSE
```

## Making Changes

### Adding a New Capability

1. Add a skill file: `.github/skills/<skill-name>/SKILL.md`.
2. If the capability has unique authoritative rules, add an instruction
   file: `.github/instructions/<topic>.instructions.md` (with frontmatter
   `description` and optional `applyTo`).
3. Register the capability in:
   - `.github/agents/abap-cds-copilot.agent.md` — capability table and
     workflow selector.
   - `.github/copilot-instructions.md` — capability router (§ 1) and a new
     section under "Capability Specifics".
   - `docs/skills-reference.md`.
   - `README.md` capabilities table.

### Updating Syntax Rules

The authoritative ABAP CDS DDL reference is
[`cds-views.instructions.md`](.github/instructions/cds-views.instructions.md).
Anything that contradicts SAP's published 7.51 specification is a bug.

When updating syntax rules, also revisit:

- `common-mistakes.instructions.md` (the pre-flight checklist)
- The "Critical Syntax Rules" quick-reference table in
  `copilot-instructions.md` § 2.4
- The validation checklist in `copilot-instructions.md` § 2.9

### Style

- Keep prose concise. The agent must be able to read the file fast.
- Use real, generic SAP examples (`KEKO`, `MARA`, `KNA1`, `T001`, etc.).
  These are public technical names and are safe to use.
- Do not reference any specific implementation, project, or customer.

## Testing Changes

There is no automated test suite. To validate changes:

1. Open the workspace in VS Code.
2. Switch to the `abap-cds-copilot` agent in Copilot Chat.
3. Run the affected capability with a representative input.
4. Verify the generated output respects the rules you changed.

## Pull Requests

- Keep PRs small and focused — one capability or one rule per PR.
- Update README and `docs/` if user-visible behaviour changes.
- Reference any GitHub Issue you are addressing in the description.

## Reporting Bugs

Open a GitHub Issue with:

- The capability you used (router entry from § 1 of
  `copilot-instructions.md`).
- The input you provided (sanitised — no real system data).
- The expected output and the actual output.
- Optionally, the reasoning if you have a hypothesis on which rule needs
  to change.
