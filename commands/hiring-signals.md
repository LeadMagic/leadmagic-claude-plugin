---
description: Inspect hiring velocity, open roles, and department growth signals for a company domain.
argument-hint: "[company domain]"
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Inspect hiring signals for the company domain in $ARGUMENTS using the bundled LeadMagic connection. Ask for the company domain if missing. Call `preview_cost` for `get_company_hiring_signals`, obtain approval, and call `get_company_hiring_signals` with `company_domain` (and `find_jobs` when the user wants individual job postings).

Summarize hiring velocity, departments hiring, and open roles returned. If the connection requires authentication or workspace selection, ask the user to reconnect LeadMagic through browser OAuth.
