# AIInvoice

Read the root `AGENTS.md`, then the selected subproject's `AGENTS.md`.
`Copilot` and `Codex` are independent examples with separate Python environments
and private billing histories. Run Python commands from the selected child,
never from the collection root.

For calendar requests at the root, use
`.agents/skills/aiinvoice-calendar/SKILL.md`. Select exactly one example and
follow its existing calendar skill. Do not assume child skills are automatically
discovered in root sessions, and do not process both calendars.

Use synthetic data for development. Never read real exports, generate invoices,
install packages, or publish changes just to test a migration or code edit.
Preserve private data, ignored files, tracker identities, locks, and completion
history. Optional MCP endpoints are for public documentation only.
