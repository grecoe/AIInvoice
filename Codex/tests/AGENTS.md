# Codex offline tests

Run from the parent `Codex` folder:

```powershell
uv run python -m unittest discover -s tests -v
uv run python -m unittest discover -s tests -p test_calendar_reader.py -v
```

Tests use `unittest`, synthetic ICS and DOCX fixtures, and temporary directories.
`test_calendar_reader.py` covers discovery/tracking and job fields;
`test_invoices.py` covers single-job generation; `test_period_invoices.py`
covers grouped billing and recovery. Follow existing
`class JobDetailsTests(unittest.TestCase)` and `test_...` names.

Patch workspace roots to temporary directories. Never use copied private
exports, histories, invoices, or `input` documents as fixtures. Preserve
independence from Copilot's environment and private state. Ask before restoring
dependencies; follow parent privacy and Git approval boundaries. Add focused
regressions for behavior changes rather than an unrelated testing framework.
