---
description: Find a named contact's verified work email at their employer domain.
argument-hint: "[first name] [last name] [employer domain]"
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Use the name and employer domain in $ARGUMENTS. Ask for any missing first name, last name, or employer domain. Call `preview_cost` for `find_work_email` first, show the credit estimate, and obtain approval before spending credits.

Call `find_work_email` with `first_name`, `last_name`, and `company_domain`. Report the returned verified work address and status, or say clearly when no verified address was available.

If the connection requires authentication or workspace selection, ask the user to reconnect LeadMagic through browser OAuth and choose their workspace.
