# Codex calendar example

This is the `Codex` folder of [AIInvoice](../README.md), migrated from
ChatGPTLocal. Open this folder as the primary project for Codex; run its Python
commands here, not at the collection root. Git is managed by the parent collection.

This folder includes persistent instructions, Codex project settings, and the
`read-google-calendar` skill for local ICS exports and batch DOCX invoices.
Its calendar capabilities mirror the Copilot example; skill locations and
development-tool settings differ. Private billing histories remain independent.

## What's here

```text
Codex/
├── AGENTS.md                         # Persistent instructions for this folder
├── .codex/
│   └── config.toml                   # Codex project settings (approvals, sandbox)
├── .agents/
│   └── skills/
│       └── read-google-calendar/     # Calendar workflow
│           ├── SKILL.md
│           └── agents/openai.yaml
├── Scripts/                          # Local calendar and invoice engine
├── tests/                            # Synthetic calendar/invoice tests
├── Templates/                        # Calendar invoice templates
├── clients.json                      # Calendar client/rate/template configuration
├── Data/                             # Private ICS exports (git-ignored)
├── CalendarData/                     # Private processing history (git-ignored)
├── Invoices/                         # Private calendar invoices (git-ignored)
├── pyproject.toml                    # Calendar dependencies
└── uv.lock                           # Exact resolved dependency versions
```

| Item | What it does |
| --- | --- |
| `AGENTS.md` | Read automatically at the start of every Codex session in this folder. It sets privacy rules, layout, and working agreements such as "ask before installing packages". |
| `.codex/config.toml` | Project settings for Codex: ask before stepping outside the sandbox, and write only inside this workspace. **Codex loads it only after you trust the project.** Instructions belong in `AGENTS.md`; Codex doesn't read instruction files from `.codex/`. |
| `read-google-calendar` skill | Reads local ICS exports and creates tracked calendar invoice batches using configured client names or explicit General-job customer fields. |

## One-time setup

Use Python 3.11 or later and [uv](https://docs.astral.sh/uv/getting-started/installation/),
the same dependency manager as the Copilot example. Ask before installing
packages. Each example maintains its own `pyproject.toml`, `uv.lock`, and `.venv`;
do not copy or share virtual environments. `requirements.txt` is no longer used.

Install uv on Windows with `winget install --id=astral-sh.uv -e`, or use the
official installation instructions linked above. On macOS, `brew install uv`
is an option if Homebrew is already installed. No PowerShell is needed on macOS.

From the repository root, on either operating system:

```powershell
uv sync --locked
```

Calendar parsing uses `icalendar`, `recurring-ical-events`, and `tzdata`.
DOCX generation uses Python's standard-library XML and ZIP tools.
`uv sync --locked` creates this repository's `.venv` using its own lockfile.
Run helpers with `uv run python`; no environment activation is needed, and
packages are not installed globally. Use `uv add` and `uv lock` when changing
dependencies, and commit this repository's manifest and lockfile together.

This repository currently uses the user-approved public Tsinghua PyPI mirror
configured in `pyproject.toml`, because the standard PyPI download host failed
TLS connections during setup. Certificate verification remains enabled.
Copilot keeps its own package-source configuration and lockfile. To return to
standard PyPI after access is restored, remove the mirror index configuration
and regenerate this repository's lockfile with `uv lock` before syncing.

## Calendar reads and batch invoices with Codex

Open `AIInvoice\Codex` as the primary project folder and invoke
`$read-google-calendar` in Codex, or select **Read calendar and create invoices**
in the app's skill picker. For example:

```text
$read-google-calendar Read my calendar from 2026-12-01 through 2026-12-08 and create invoices for all valid pending jobs.
```

The skill uses the same local Python engine as the Copilot example, with no
Copilot dependency. It creates invoices unless you explicitly request read-only
operation. The direct CLI creates invoices only with `--create-invoices`:

```powershell
uv run python -m Scripts.calendar_reader read --start 2026-12-01 --end 2026-12-08
uv run python -m Scripts.calendar_reader read --start 2026-12-01 --end 2026-12-08 --create-invoices
uv run python -m Scripts.calendar_reader read --ics-file "Data\calendar.ics" --start 2026-12-01 --create-invoices
```

Run from the repository root. On macOS, use the same `uv run python` prefix and
native paths such as `Data/calendar.ics`. An end date includes the whole day in the selected calendar
time zone. Without an end date, the read stops at the current instant.

`Data/` holds private exports. If it contains more than one ICS file, select one
explicitly. Google edits require a fresh manual export; this is not a live
connection. `CalendarData/events.json` preserves event identities and processing
history, and `Invoices/` holds generated DOCX files. All three directories and
ICS files are Git-ignored. Templates are in `Templates/`, and `clients.json`
configures JobCode, client name, rates, mileage allowance, and template path.
The supplied templates contain fictional issuer details. Keep personalized
copies under Git-ignored `Templates/private/` and select them in local configuration;
never publish real issuer details or the original source invoice documents.

### Required job details

Calendar invoices may include configured client
names or explicitly labeled General-job customer fields and be generated as a
requested batch without per-job confirmation.
Calendar job descriptions must provide JobCode, JobType, Hours, Location,
and Description; onsite jobs also require Mileage. JobId is optional but must
be nonempty when supplied. MCDHH alone requires RequestId, preserving leading
zeros. The title must contain `Billable:`, ignoring case. Location and Description
support multiple lines. Hours are finite and nonnegative, never inferred from
event duration. Optional OnSiteHours specifies the onsite portion of total
Hours for mixed work; use JobType: onsite, with 0 <= OnSiteHours <= Hours.
See [the per-code event format](Templates/CalendarEventFormat.md) and
[the calendar skill](.agents/skills/read-google-calendar/SKILL.md).
Copyable synthetic jobs for all five codes are in
[CalanderEventsExample.md](Templates/CalanderEventsExample.md).

For one-off customers, use `JobCode: General`, not `JobId: General`. Keep an
optional individual job reference in JobId and add both customer labels:

```text
JobCode: General
JobId: EXAMPLE-001
JobType: remote
Hours: 2
Location: Remote
Description: Provide remote setup assistance.
CustomerName: Example Company
CustomerAddress: 100 Example Lane
Suite 2
Sampletown, MA 00000
```

CustomerName must be nonempty. The CustomerAddress label is required, but its
value may be blank. A supplied address continues until the next recognized
label and is the customer's billing address, separate from the required job
Location. They are stored as customer_name and customer_address.
BU, MCDHH, DPC, and Harvard use configured institutional recipients, including
partial addresses without named personal contacts; they do not require these
customer fields. General groups separately by the exact billing name/address.

### Invoice templates and client rates

| JobCode | Current Word template | Remote/hour | Onsite/hour |
| --- | --- | --- | --- |
| BU | `Templates/BUTemplateNew.docx` | $86 | $91 |
| MCDHH | `Templates/MCDHHTemplateNew.docx` | $79 | $84 |
| DPC | `Templates/DPCTemplateNew.docx` | $79 | $84 |
| Harvard | `Templates/HarvardTemplateNew.docx` | $115 | $120 |
| General | `Templates/GeneralTemplateNew.docx` | $79 | $84 |

`BaseTemplateNew.docx` is the shared synthetic layout. Rates and assumptions
are independently configured in clients.json and explained in the event guide;
never infer rates from job text. The user-directed base-plus-$5 assumption is
not proof that every remote/onsite rate was observed in an original invoice.
DPC/MCDHH bill $0.70/mile plus miles/50*$39.50 travel time. General bills mileage
without travel time. BU/Harvard allowances are unconfirmed: positive mileage
fails explicitly until configured. Use Decimal arithmetic and round only each
final invoice total half up to cents.

All supplied clients use InvoiceMode: period. Generate one invoice per code
over the requested date span, with General separated by billing recipient.
Only unprocessed jobs overlapping the span are invoiced. Spans may cross months;
cached jobs outside the span remain pending. Previously processed overlaps are
reported as skipped, never rebilled. Invalid billable jobs block their code;
partial reads, unidentified billable jobs, and discovery --query prevent safe
consolidation. Explicit legacy InvoiceMode: job retains single-job behavior,
including JobId filenames and cached retries outside the discovery span.

Named-client files use `Invoices/[JobCode]_[MMDDYYYY start]_[MMDDYYYY end].docx`.
General uses `Invoices/General_[client initials]_[MMDDYYYY invoice date].docx`,
with one date and the full billing span inside the document. Invoice date is
the span's final included day. Leave `[ENTER INVOICE NUMBER]` and
`[ENTER INVOICE DESCRIPTION]` in the intro table for manual entry in Word;
the latter is independent of job descriptions.
Assignment rows print dates only, with no Time column. The bottom table shows
total remote and/or onsite hours at each current rate, with one row per applicable
type. Miles, Mileage, and Travel use separate lines in reimbursement cells.

Only a verified save marks the entire group's jobs processed under the tracker
lock. Existing invoice files are never overwritten; conflicts remain pending
for review. Matching General initials/date filenames also cause explicit conflicts.
Recover a failed tracker save by retrying the same span and configuration;
saved membership blocks duplicate billing through a different span.
A read-only run still updates the tracker but creates no invoices.
The workflow never sends invoices or modifies Google.

For a routine successful calendar invoice run, the expected agent response
identifies the local file, combined total across customers, and remaining work:

```text
Created: Invoices\BU_12012026_12072026.docx
Total invoiced: $172.00
Remaining valid pending jobs: 0
```

Actual paths come from the helper. Recovered files are labeled `Recovered:`;
multiple invoices include the total count and every created/recovered path.
The helper's top-level `invoice_total` sums finalized, individually rounded
invoice totals including reimbursements; skipped and failed invoices are excluded.
Each invoice also provides its own `invoice_total`, as a two-decimal string.
Zero invoices and a $0.00 total are reported explicitly. Errors, validation warnings,
transition notifications, and nonzero already_processed_count are always included. Routine success
responses omit delivery-status disclaimers; read details are included for
read-only runs or when requested.

The calendar engine, client configuration, synthetic templates, and offline
tests mirror the Copilot example. Codex retains its own skill,
dependency manifest, lockfile, and environment.
Private exports, trackers, and generated invoices are not synchronized.
Use one workspace for actual billing, not both, or their independent processing
histories can diverge and produce duplicate invoices.

Offline development checks (synthetic data only):

```powershell
uv run python -m unittest discover -s tests -v
uv run python -m Scripts.calendar_reader --help
uv run python -m Scripts.calendar_reader read --help
```

For the complete calendar command reference, date boundaries, validation rules,
and Codex examples, see [TECHNICAL_README.md](TECHNICAL_README.md).

## Why skills instead of slash commands

You asked for reusable slash-command workflows. Codex used to support custom
prompts (Markdown files in `~/.codex/prompts/`, run as `/prompts:name`). That
feature is **deprecated**. Custom prompts were also global only, so a repository
couldn't share them. Skills replace them:

- A skill can live in the repository, so it travels with the project.
- A skill can bundle scripts and reference files, not just a prompt.
- You still run a skill on demand (`@` in the app, `$name` or `/skills` in Codex).
  Codex can also choose a skill on its own when your request matches its description.

---

## How reusable skills work in the ChatGPT app

**What a skill is.** A skill is a folder with a `SKILL.md` file. The file starts
with a `name` and a `description`, followed by instructions. A skill can also
include `scripts/`, `references/`, `assets/`, and an optional
`agents/openai.yaml` for display details and invocation policy. Skills follow the
open [Agent Skills](https://agentskills.io) format, so the same folder works in
the ChatGPT desktop app, the Codex CLI, and the IDE extension.

**How they load.** Codex starts with only each skill's name and description. It
reads the full `SKILL.md`, and any scripts or references, only when it uses
that skill. Many skills can be installed without filling up the context, but the
description has to say clearly *when* to use the skill.

**How they run.**

- **Explicitly:** type `@` in the ChatGPT app, or `$skill-name` or `/skills` in
  Codex, and pick the skill.
- **Implicitly:** Codex picks a skill when your request matches its description.
  To require explicit selection, set `policy.allow_implicit_invocation: false` in
  `agents/openai.yaml`.
- The app's **Skills** view lists the skills available across your projects.

**Where Codex looks.** For a project, the app reads `AGENTS.md`, skills, and
`.codex/config.toml` from the **primary** folder only. Other attached folders
are available to work in, but their skills and instructions aren't loaded.
Codex picks up skill changes automatically. If a change doesn't show up, restart
the app.

### Is there a global location?

Yes. Each kind of setting has a global home that applies in every folder:

| What | Global location (this computer) | Repository location | Notes |
| --- | --- | --- | --- |
| Skills | `~/.agents/skills/` → `C:\Users\grecoe\.agents\skills\` | `.agents/skills/` | The global folder already exists and contains `microsoft-foundry`. |
| Instructions | `~/.codex/AGENTS.md` (or `AGENTS.override.md`) | `AGENTS.md` at the root or in subfolders | Global instructions come first; files closer to your working folder come later and take priority. The combined limit is 32 KiB by default. |
| Settings | `~/.codex/config.toml` | `.codex/config.toml` | Project settings override global settings and load only for trusted projects. |

Codex looks for skills in `.agents/skills` in every folder from your working
folder up to the repository root, then in your user folder, then in
admin-managed folders, then in the skills built into Codex (such as
`skill-creator` and `skill-installer`). `CODEX_HOME` changes where `~/.codex`
points.

**Which location to use:**

- **Only this project needs it:** keep it in `.agents/skills/` here, as with
  `read-google-calendar`.
- **You want it in every folder:** copy or move the skill folder into
  `C:\Users\grecoe\.agents\skills\`.
- **You want to share it, or use it in ChatGPT Chat and Work on the web or phone:**
  package it as a **plugin**. Standalone skills work in the desktop app, CLI, and
  IDE. Skills inside a plugin are also available in ChatGPT Chat and Work on the
  web, desktop, and mobile.

To turn off a skill without deleting it, add a `[[skills.config]]` entry in
`~/.codex/config.toml`.

Sources: OpenAI documentation on [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md),
[skills](https://learn.chatgpt.com/docs/build-skills),
[configuration](https://learn.chatgpt.com/docs/config-file/config-basic), and
[custom prompts (deprecated)](https://learn.chatgpt.com/docs/custom-prompts).
Check these pages when you upgrade, because the app is changing quickly.
