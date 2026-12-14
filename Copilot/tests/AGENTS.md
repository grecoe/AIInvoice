# Copilot offline tests

Run from the parent `Copilot` folder:

```powershell
uv run python -m unittest discover -s tests -v
uv run python -m unittest discover -s tests -p test_calendar_reader.py -v
```

Tests use standard-library `unittest`, temporary directories, synthetic ICS
exports, and synthetic DOCX packages. Calendar discovery and tracking cases live
in `test_calendar_reader.py`, single-job billing in `test_invoices.py`, and grouped
spans/recovery in `test_period_invoices.py`. Follow the existing
`class JobDetailsTests(unittest.TestCase)` and `test_...` naming style.

Do not use the copied private `Data`, `CalendarData`, `Invoices`, or original
documents as fixtures. Patch helper roots to temporary directories and preserve
the existing isolation. Add focused regression cases for changed behavior;
there is no separate test framework or build step. Follow parent Git approval
and privacy boundaries.
