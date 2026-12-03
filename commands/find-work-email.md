---
description: Find a named contact’s verified work email at their employer domain.
argument-hint: "[first name] [last name] [employer domain]"
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Use the name and employer domain in $ARGUMENTS. Ask for any missing first name, last name, or domain. Use the bundled LeadMagic business connection to show the estimate from `preview_cost` for `find_work_email`. Obtain approval before spending credits. Call `find_work_email` with `first_name`, `last_name` and `company_domain`. Report the returned verified work address or say that no verified work address was available.

If the connection requires authentication, ask the user to reconnect it through browser OAuth.
