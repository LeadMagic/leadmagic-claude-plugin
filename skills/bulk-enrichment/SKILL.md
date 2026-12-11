---
name: bulk-enrichment
description: Enrich uploaded CSVs or multi-row B2B contact and company lists using LeadMagic bulk jobs.
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

# Bulk CSV and list enrichment

Use bulk enrichment whenever a request covers more than 5 rows instead of calling single-row enrichment in a loop.

- When the user attaches a CSV file in chat, call `process_attached_csv` once (do not follow with manual mapping or submit calls).
- For inline rows, pasted CSV text, or a file URL, call `submit_detected_bulk_job`. The first call returns a cost quote and `confirmation_token` without starting paid work; show the scope and cost estimate and re-submit with the `confirmation_token` only after the user agrees.
- Poll job completion with `get_bulk_job_status` and read results with `get_bulk_job_rows` (or inspect prior jobs with `list_bulk_jobs`).

If the connection requires authentication or workspace selection, ask the user to reconnect LeadMagic through browser OAuth and choose their workspace.
