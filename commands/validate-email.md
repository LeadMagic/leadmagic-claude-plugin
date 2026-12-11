---
description: Validate a B2B work email address for deliverability and mailbox status.
argument-hint: "[work email]"
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Validate the work email in $ARGUMENTS using the bundled LeadMagic connection. Ask for the email address if missing. Call `preview_cost` for `validate_work_email`, obtain approval, then call `validate_work_email` with `email` and summarize deliverability, catch-all status, and company match fields returned.

If the connection requires authentication or workspace selection, ask the user to reconnect LeadMagic through browser OAuth.
