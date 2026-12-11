---
name: account-research
description: Research B2B companies by domain using LeadMagic firmographics, funding, competitors, hiring signals, and open jobs.
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

# Research a B2B account

Ask for the company domain (for example, `stripe.com`) if it is missing or ambiguous. Use the bundled LeadMagic connection.

- Prefer `account_intel` for a complete company briefing (firmographics, funding, competitors, tech stack, and open jobs in parallel).
- Use `research_account` for a lighter snapshot, `enrich_company` for firmographics only, `find_company_funding` for funding rounds, `get_company_hiring_signals` / `find_jobs` for hiring intent, and `find_lookalike_companies` / `search_companies` for account discovery.
- Call `preview_cost` first and obtain user approval before running paid lookups. Call `check_credit_balance` (free) to verify credits and active workspace.

Summarize only verified facts returned and label missing or empty sections as unavailable. Never invent domains, revenue, headcount, or contact details. If the connection requires authentication or workspace selection, ask the user to reconnect LeadMagic through browser OAuth and choose their workspace.
