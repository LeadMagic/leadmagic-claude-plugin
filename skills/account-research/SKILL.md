---
name: account-research
description: Look up business facts about a named company when the user supplies its domain.
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

# Research a company

Ask for the company domain if it is missing or ambiguous. Use the bundled LeadMagic business connection. Call `preview_cost` with `tool: enrich_company`, show the estimate, and obtain approval before spending credits. Call `enrich_company` with the same `company_domain`.

Summarize the company fields returned. Label missing details as unavailable. If the connection requires authentication, ask the user to reconnect it through browser OAuth.
