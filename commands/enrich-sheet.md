---
description: Inspect, clean, or enrich a LeadMagic Table with explicit quote approval.
argument-hint: "[table name or goal]"
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Work with LeadMagic Tables for the request in $ARGUMENTS using the bundled LeadMagic connection.

1. Call `list_sheets` to resolve the target table ID, then `get_sheet` for column keys and `get_sheet_stats` / `read_sheet_rows` to inspect current values.
2. Never mutate cells or delete rows without explicit user authorization.
3. Before running any paid enrichment column (`run_sheet_column`), request a quote without a `confirmation_token` (use `sample_size: 3` on large fills), show the scope and credit quote, and re-submit with the `confirmation_token` only after the user approves.

If Tables is not enabled on the active workspace or authentication expired, report the exact status and guide the user to reconnect LeadMagic through browser OAuth.
