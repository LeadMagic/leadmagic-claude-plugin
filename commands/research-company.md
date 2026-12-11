---
description: Run a full B2B account briefing for a company domain.
argument-hint: "[company domain]"
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Research the company domain in $ARGUMENTS using the bundled LeadMagic connection. Ask for the company domain if it is missing or ambiguous.

Call `preview_cost` for `account_intel` first, show the credit range, and obtain approval before spending credits. Then call `account_intel` with `company_domain` (or `enrich_company` if the user asks for firmographics only) and summarize only the verified facts returned, labeling missing sections as unavailable.

If the connection requires authentication or workspace selection, ask the user to reconnect LeadMagic through browser OAuth and choose their workspace.
