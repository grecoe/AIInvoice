# Codex calendar engine

Run from the parent `Codex` folder:

```powershell
uv run python -m Scripts.calendar_reader --help
uv run python -m Scripts.calendar_reader read --help
uv run python -m unittest discover -s tests -v
```

Read the parent `AGENTS.md` for the full calendar contract. Ask before restoring
missing packages. `calendar_reader.py` owns CLI parsing, discovery, locking, and
tracking; `job_details.py` validates labels; `invoices.py` handles DOCX and billing;
`period_invoices.py` owns span grouping and recovery.

Preserve typed helpers such as `parse_date(value: str) -> date`, four-space
indentation, snake_case names, Decimal arithmetic, and `from Scripts` imports.
`ROOT` must resolve to `Codex`, not the collection root. Preserve bounded reads,
path checks, locks, no-overwrite invoice publication, and atomic tracker updates.
Use synthetic tests only; never validate changes with real billing data.
Cross-project changes must preserve mirrored calendar capabilities and
tool-specific configuration. Follow parent Git approval boundaries.
