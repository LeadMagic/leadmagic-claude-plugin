---
description: Check the signed-in LeadMagic workspace's credit balance and granted workspaces.
disallowed-tools: Bash, PowerShell, Read, Glob, Grep, Edit, Write, NotebookEdit, Monitor, REPL, Agent
---

Call `check_credit_balance` with no arguments on the bundled LeadMagic connection and report the available credit balance, active workspace, and any additional granted workspaces. If authentication has expired or workspace consent is required, ask the user to reconnect LeadMagic through browser OAuth and choose their workspace.
