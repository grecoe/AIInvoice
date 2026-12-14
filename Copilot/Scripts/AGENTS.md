# Copilot calendar engine

Run from the parent `Copilot` folder:

```powershell
uv run python -m Scripts.calendar_reader --help
uv run python -m Scripts.calendar_reader read --help
uv run python -m unittest discover -s tests -v
```

Use the parent `AGENTS.md` for the full calendar and invoice contract.
`calendar_reader.py` owns CLI parsing, bounded discovery, locking, and tracking;
`job_details.py` validates labeled fields; `invoices.py` handles DOCX and billing;
`period_invoices.py` handles grouped spans and recovery. The template creation
module operates on synthetic examples only.

Preserve typed helpers such as `parse_date(value: str) -> date`, four-space
indentation, snake_case names, Decimal arithmetic, and `from Scripts` imports.
`ROOT` derives from the module location and must continue to resolve to `Copilot`,
not the collection root. Keep path validation, no-overwrite publication, locks,
and atomic tracker saves intact. Update synthetic tests for behavior changes.
Never run real exports or invoices to validate edits. Keep commits local unless
the user explicitly authorizes publishing.
