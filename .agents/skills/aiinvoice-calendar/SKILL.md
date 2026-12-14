---
name: aiinvoice-calendar
description: Route calendar reads and invoice requests from the AIInvoice collection root to exactly one example, Copilot or Codex. Use when working at the collection root or when choosing between its two calendar workflows. Do not process both billing histories.
---

# Select one calendar example

1. Resolve the user's requested target: `Copilot` or `Codex`. If it is not
   explicit, ask which example to use before inspecting exports or trackers.
   The assistant's own identity does not select a billing history.
2. Read the root `AGENTS.md`, the selected child's `AGENTS.md`, and its skill:
   - Copilot: `Copilot/.github/skills/read-google-calendar/SKILL.md`.
   - Codex: `Codex/.agents/skills/read-google-calendar/SKILL.md`.
3. Follow that child's workflow without reimplementing parsing, billing,
   validation, or completion tracking. Its "repository root" means the selected
   child's working directory. Keep all file arguments scoped appropriately.
4. Run each command with the selected child as its working directory. On Windows,
   change to `Copilot` or `Codex` inside the command invocation, then run
   `uv run python -m Scripts.calendar_reader ...`. Do not assume a directory
   change persists between tool calls. Do not run these modules at the collection
   root, where there is no Python project.
5. Ask before restoring missing dependencies. Preserve separate environments
   and lockfiles. Do not copy environments from old repositories.
6. Require the dates and calendar selection described by the child skill.
   Honor read-only/preview requests by omitting `--create-invoices`; explain that
   local tracking still updates. Never treat development work as authorization
   to read real calendars or create invoices.
7. Process only the selected example. Never copy or merge trackers, exports,
   generated invoices, or completion flags between examples. Warn against
   invoicing the same calendar from the other example or the old repositories.
8. Report paths relative to the collection root, prefixed with `Copilot` or
   `Codex`, while preserving the child's required totals, pending counts,
   warnings, errors, and processed-overlap notifications. Never send private
   content to documentation MCP servers.
