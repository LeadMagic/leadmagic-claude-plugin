---
description: Find decision-makers or a specific role holder at a target company domain.
argument-hint: "[company domain] [optional role or department]"
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Use the company domain (and optional role/department) in $ARGUMENTS. Ask for the company domain if missing.

- If the user asked for a specific single role or title (e.g., VP Sales, CISO, Head of Marketing), preview cost for `find_people_by_role`, obtain approval, and call `find_people_by_role`. Report a miss cleanly without fabricating names.
- If the user asked for leadership or a buying committee, preview cost for `find_decision_makers`, obtain approval, and call `find_decision_makers` with `company_domain`.

Do not enrich emails or mobile numbers unless the user asks for contact channels. If the connection requires authentication or workspace selection, ask the user to reconnect LeadMagic through browser OAuth.
