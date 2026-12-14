---
description: Create a new LeadMagic Table with columns and initial rows.
argument-hint: "[table name and columns]"
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Create a LeadMagic Table for the request in $ARGUMENTS using the bundled LeadMagic connection.

1. Call `create_sheet` with a clear table name, then inspect its initial columns with `get_sheet`.
2. Add the requested manual, formula, AI, or business-enrichment columns in one batch with `add_sheet_columns`, and add any supplied rows with `add_sheet_rows`.
3. Do not run paid enrichment or AI columns automatically. If the user wants to run a computed column, request a quote with `run_sheet_column` without a `confirmation_token`, show the scope and credit estimate, and run only after explicit user approval.

If Tables is not enabled on the active workspace or authentication expired, report the exact status and guide the user to reconnect LeadMagic through browser OAuth.
