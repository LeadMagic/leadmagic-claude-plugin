---
name: contact-lookup
description: Find verified B2B work emails at a named employer domain or enrich work-email columns in LeadMagic Tables.
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

# Find verified B2B work emails

Use the bundled LeadMagic connection. Always preview credit costs with `preview_cost` and obtain approval before running paid lookups.

- Use `find_work_email` with `first_name`, `last_name`, and `company_domain` to find a verified work email at that employer domain.
- Return only verified work email addresses at the named employer domain. Report exact verification statuses and misses clearly when no verified work email is available.
- For lists larger than 5 contacts, build or update a LeadMagic Table (`create_sheet`, `add_sheet_rows`, `add_sheet_columns` with `email_finder` or `email_validation`, and quote-approved `run_sheet_column`) rather than looping single-row calls.

If authentication has expired or workspace consent is required, ask the user to reconnect LeadMagic through browser OAuth and select their workspace.
