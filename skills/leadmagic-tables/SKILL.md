---
name: leadmagic-tables
description: Build, inspect, clean, and enrich LeadMagic Tables with work-only enrichment, AI, and formula columns over OAuth.
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

# LeadMagic Tables workflows

Use the bundled LeadMagic connection when the active workspace has LeadMagic Tables enabled.

1. Resolve existing tables with `list_sheets` or create a new one with `create_sheet`. Inspect schema and stable column keys with `get_sheet`, and read counts and rows with `get_sheet_stats` and paginated `read_sheet_rows`.
2. Batch column creation and configuration with `add_sheet_columns` (or `add_sheet_column` and `configure_sheet_column` for individual columns), add rows with `add_sheet_rows`, and apply explicit user-authorized edits with `set_sheet_cells`. Use `extract_sheet_json_field` and `list_sheet_column_fields` to pull structured fields into dedicated columns, and `draft_sheet_ai_prompt` for AI column prompts. Preserve original columns unless asked to replace them.
3. Every paid `run_sheet_column` run is two-phase: call without `confirmation_token` first (use `sample_size: 3` and `wait_seconds: 45` on new fills) to get the quote, show the scope and credit range, and resend with the returned `confirmation_token` only after the user approves.
4. Track run progress with `list_sheet_runs`, `get_sheet_run`, and `list_sheet_run_rows`, pause or cancel with `pause_sheet_run` / `cancel_sheet_run`, and re-read rows with `read_sheet_rows` before claiming completion.
5. Never delete rows (`delete_sheet_rows`) or columns (`delete_sheet_column`) without explicit user authorization; restore mistakes with `restore_sheet_rows` / `restore_sheet_column`.

If Tables is unavailable on the active workspace or authentication expired, report the exact status and guide the user to reconnect LeadMagic through browser OAuth and select the right workspace.
