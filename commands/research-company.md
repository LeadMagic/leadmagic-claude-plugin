---
description: Look up available company facts by employer domain.
argument-hint: "[company domain]"
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Research the company domain in $ARGUMENTS using the bundled LeadMagic business connection. Ask for the domain if it is missing. Show the estimate from `preview_cost` for `enrich_company` and obtain approval before spending credits. Call `enrich_company` with `company_domain` and summarize only the returned facts.

If the connection requires authentication, ask the user to reconnect it through browser OAuth.
