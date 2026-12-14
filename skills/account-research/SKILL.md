---
name: account-research
description: Look up verified B2B company firmographics by employer domain and organize target accounts in LeadMagic Tables.
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

# Research a B2B company

Ask for the company domain (for example, `example.com`) if it is missing or ambiguous. Use the bundled LeadMagic connection.

- Call `preview_cost` for `enrich_company` first and obtain user approval before spending credits. Call `check_credit_balance` (free) to verify remaining credits and the active workspace.
- Call `enrich_company` with `company_domain` to retrieve verified business firmographics (company name, industry, employee count, founded year).
- For lists of companies or multi-column account research, build or update a LeadMagic Table (`create_sheet`, `add_sheet_rows`, `add_sheet_columns`, and quote-approved `run_sheet_column`) instead of looping single lookups.

Summarize only verified facts returned and label missing fields as unavailable. Never invent domains, revenue, headcount, or contact details. If the connection requires authentication or workspace selection, ask the user to reconnect LeadMagic through browser OAuth and choose their workspace.
