---
description: Look up verified B2B company firmographics for an employer domain.
argument-hint: "[company domain]"
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Research the company domain in $ARGUMENTS using the bundled LeadMagic connection. Ask for the company domain if it is missing or ambiguous.

Call `preview_cost` for `enrich_company` first, show the credit range, and obtain approval before spending credits. Then call `enrich_company` with `company_domain` and summarize only the verified firmographics returned, labeling missing fields as unavailable.

If the connection requires authentication or workspace selection, ask the user to reconnect LeadMagic through browser OAuth and choose their workspace.
