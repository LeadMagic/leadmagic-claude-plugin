---
name: contact-lookup
description: Find and verify B2B contacts, work emails, mobile numbers, job changes, and decision-makers using LeadMagic.
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

# Find and enrich B2B contacts

Use the bundled LeadMagic connection. Always preview credit costs with `preview_cost` and obtain approval before running paid enrichment.

- Use `find_work_email` (`first_name`, `last_name`, `company_domain`) for a verified work email and `validate_work_email` to verify an existing email address.
- Use `enrich_contact` for a full contact dossier, `b2b_profile_to_work_email` to resolve a professional profile URL, `detect_job_change` to check whether a contact still works at an expected employer, and `find_mobile_number` only when the user explicitly requests phone enrichment.
- For leadership at a company, call `find_decision_makers`. For a single specific role or title, call `find_people_by_role` first and report a miss cleanly instead of substituting unverified search results.
- For lists larger than 5 people, switch to bulk enrichment (`submit_detected_bulk_job`) or LeadMagic Tables rather than looping single-row calls.

Report exact verification statuses and misses clearly. If authentication has expired or workspace consent is required, ask the user to reconnect LeadMagic through browser OAuth and select their workspace.
