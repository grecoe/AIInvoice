# AIInvoice

Two examples of using a coding assistant to read an exported calendar and
generate local Word invoices: **GitHub Copilot** and **OpenAI Codex**. Open the
folder for the assistant you want to use, not its `Scripts` or `CalendarData`
subfolder.

| Example | Setup and usage | Command reference |
| --- | --- | --- |
| GitHub Copilot | [Copilot README](Copilot/README.md) | [Technical guide](Copilot/TECHNICAL_README.md) |
| OpenAI Codex | [Codex README](Codex/README.md) | [Technical guide](Codex/TECHNICAL_README.md) |

Both examples read a **local Google Calendar ICS export**, not a live calendar.
They need no Google OAuth, API credentials, or calendar MCP server. They never
change Google events, send invoices, or schedule work. Both expose the same
calendar workflow through their development tool's skill format.

Use the selected example's README for prerequisites, installation, calendar
preparation, skill invocation, invoice generation, and troubleshooting. Those
instructions belong to the child project rather than being duplicated here.

Each folder owns its own dependencies, lockfile, virtual environment, and private
billing history. Run Python commands from that folder, never from the collection
root, and create a fresh environment on each machine.

## Work on both examples from the root

Open `C:\gitrepogrecoe\AIInvoice` in your editor, or start `copilot` or `codex`
there. The root `AGENTS.md` describes both projects, `.github/copilot-instructions.md`
routes Copilot, and `.codex/config.toml` supplies conservative Codex settings.
Existing subproject `AGENTS.md` files remain authoritative for their folders.
In inherited documentation, "repository root" in a subproject means that
**subproject's working folder**, not the collection root.

The shared root skill is deliberately named `aiinvoice-calendar` so it does not
collide with the two existing `read-google-calendar` skills. Root sessions do not
need automatic discovery of child-folder skills:

```text
Copilot CLI:
/aiinvoice-calendar Use Copilot only. Read 2026-12-01 through 2026-12-08, read only; do not create invoices.

Codex CLI / IDE:
$aiinvoice-calendar Use Codex only. Read 2026-12-01 through 2026-12-08, read only; do not create invoices.
```

For development, a normal request such as "compare the invoice validation in
Copilot and Codex; do not process calendars" works without invoking a skill.
Commands must run inside the relevant folder. There is intentionally no shared
Python environment, tracker, invoice output, or command that invoices both.

`.mcp.json` configures optional **public documentation only** servers for Copilot
CLI; `.vscode/mcp.json` provides equivalent VS Code endpoints. They are not needed
to run this example. Codex uses its own TOML configuration, not these JSON files;
no Codex MCP server is required or configured. Never send private calendar or
invoice content to any documentation service.

## Development

Follow the [collection development instructions](AGENTS.md) and the selected
child's instructions: [Copilot](Copilot/AGENTS.md) or [Codex](Codex/AGENTS.md).
They define validation commands and when to check both examples. Use synthetic
data and temporary files; do not process real exports or generate real invoices
to validate development changes.

## Migration and privacy

`Copilot` was copied from `Calendar`; `Codex` was copied from the full
`ChatGPTLocal` project, not just its `CalendarData` directory. Source Git metadata,
virtual environments, and caches were excluded. The collection keeps its
original Git repository and license; each example retains its source license.
Source repositories and folders were not deleted, committed, or pushed.

The owner-approved local migration includes existing private data, but **Git
does not back it up**. Both nested `.gitignore` files are preserved, and the root
`.gitignore` extends their protections to the collection. Exports, trackers,
invoices, source billing documents, personalized templates, credentials, and
environments must remain ignored. A new clone will not contain those files.
Before deleting either original repository, make an independent private backup
and confirm the copied histories and invoices are complete. Before any future
commit, inspect `git status` and the staged diff for private information.

**Do not invoice the same calendar from both examples or continue billing in the
old copies.** Their histories are independent and can diverge, causing duplicate
billing. The migration copies existing state without merging or reinterpreting it.

### Retired document-billing workflow

Codex's legacy `billing-to-invoice` workflow was intentionally removed so both
examples support the same calendar workflow. Its skill, document extraction and
generation scripts, field definitions, display configuration, and document-only
PyMuPDF and python-docx dependencies were removed; it was not ported to Copilot.
Calendar helpers, templates, client configuration, and private billing histories
were preserved. Legacy `input` and `output` files remain private and ignored;
retiring the workflow does not authorize deleting those files.
