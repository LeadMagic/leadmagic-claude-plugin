---
name: leadmagic-tables
description: Inspect, clean, and enrich LeadMagic Tables and inspect connected CRM integrations over OAuth.
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

# LeadMagic Tables and CRM workflows

Use the bundled LeadMagic connection when the active workspace has LeadMagic Tables enabled.

1. Resolve tables with `list_sheets`, inspect schema and stable column keys with `get_sheet`, and read counts/rows with `get_sheet_stats` and paginated `read_sheet_rows`.
2. Batch column creation with `add_sheet_columns`, row additions with `add_sheet_rows`, and explicit user-authorized cell updates with `set_sheet_cells`. Preserve original columns unless asked to replace them.
3. Every paid `run_sheet_column` run is two-phase: call without `confirmation_token` first (use `sample_size: 3` and `wait_seconds: 45` on new fills) to get the quote, show the scope and credit range, and resend with the returned `confirmation_token` only after the user approves.
4. Check run progress with `list_sheet_runs`, `get_sheet_run`, and `list_sheet_run_rows`, then re-read rows with `read_sheet_rows` before claiming completion.
5. Inspect connected CRMs starting with `list_cloud_connections`, then `list_cloud_crm_objects`, `list_cloud_crm_fields`, and `list_cloud_crm_filters` before any confirmed `import_cloud_crm`.

If Tables is unavailable on the active workspace or authentication expired, report the exact status and guide the user to reconnect LeadMagic through browser OAuth and select the right workspace.
