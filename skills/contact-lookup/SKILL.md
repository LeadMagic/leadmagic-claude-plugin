---
name: contact-lookup
description: Find a named person’s verified work email at a known employer using their first name, last name and company domain.
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

# Find a work email

Use the bundled LeadMagic business connection. Ask for any missing first name, last name or employer domain. Call `preview_cost` with `tool: find_work_email`, show the estimate, and obtain approval before spending credits.

Call `find_work_email` with `first_name`, `last_name` and `company_domain`. Report the verified work address returned for the requested employer. If there is no such result, report the miss and stop. If the connection needs authentication, ask the user to reconnect it through browser OAuth.
