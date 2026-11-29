---
description: Find contacts who changed jobs — champion tracking with LeadMagic job-change detection
argument-hint: "[profile URLs, work emails, or an attached CSV]"
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Run a job-change sweep over: $ARGUMENTS

For a local path, ask the user to attach the CSV or paste the contact rows.

1. **Preflight.** Call `check_credit_balance` and `preview_cost` (job-change checks are paid per contact). State the total and confirm.
2. **Run the sweep.**
   - **Attached CSV:** open `process_attached_csv` and have the user select job-change enrichment in the widget. The widget handles upload and submission. Follow the resulting job directly.
   - **Up to 5 inline contacts:** call `detect_job_change` per contact, with `profile_url` (the full URL; the path ends in `in/{slug}`) or `work_email`, plus `company_domain` / `company_name` for the expected employer.
   - **More than 5 inline contacts:** use `submit_detected_bulk_job` with `enrichment: "job_change"` (confirm with the token), or a `job_change_detector` column in a sheet. Never loop the single tool.
3. **Read the results.** Treat only a clear "yes" as a mover. Inconclusive results mean "recheck next sweep", not a move.
4. **Movers only:** find the new work email with `find_work_email` at the new domain (bulk or sheet for more than 5 people).
5. **Output.** A movers table: old company → new company, new title, fresh email. Report credits spent, and suggest re-running the sweep periodically.
