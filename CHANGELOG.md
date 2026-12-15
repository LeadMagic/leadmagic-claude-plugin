# Changelog

## Unreleased

- Run both strict Claude Code validators in CI. Check the published component list, manifest identity, privacy link, and file constraints.
- Document contributor validation and the separate GitHub marketplace and Claude directory publication paths.

## 0.5.0 — 2026-12-14

- Connect the bundled MCP server to the dedicated business-data and LeadMagic Tables endpoint (`https://mcp.leadmagic.io/mcp/anthropic`) over browser OAuth.
- Emphasize LeadMagic Tables workflows (`leadmagic-tables` skill, `/leadmagic:enrich-sheet`, `/leadmagic:create-table`) alongside company firmographics (`enrich_company`), verified work email lookup (`find_work_email`), cost previews (`preview_cost`), and credit balance checks (`check_credit_balance`).
- Remove personal-field tools and references so the plugin stays strictly scoped to business records and workspace tables.

## 0.4.0 — 2026-12-10

- Connect the bundled MCP server directly to the full hosted LeadMagic endpoint (`https://mcp.leadmagic.io/mcp`) with workspace selection over browser OAuth.
- Restore and expand commands (`research-company`, `find-work-email`, `validate-email`, `find-buyers`, `hiring-signals`, `enrich-sheet`, `check-credits`) and skills (`account-research`, `contact-lookup`, `leadmagic-tables`, `bulk-enrichment`).

## 0.3.30 — 2026-12-08

- Name the bundled server `leadmagic` again, as in earlier releases, and refer to it as the LeadMagic connection. The endpoint and tools are unchanged.

## 0.3.29 — 2026-12-03

- Declare the privacy policy URL in the plugin manifest for the Claude directory listing.

## 0.3.28 — 2026-12-03

- Keep documentation, support, privacy, and terms links in the README.
- Use the existing commands and skills for company research, work email lookup, and credit checks. Remove the subagent that depended on Claude Code tool identifiers.

## 0.3.27 — 2026-12-03

- Link Claude Code’s plugin homepage to the installation guide and clarify how to connect the bundled server.
- Document the directory’s repository-root path and check that its listing fields appear only in the plugin manifest.

## 0.3.26 — 2026-11-29

- Use the dedicated business-data endpoint for company research, verified work email at a named employer, pricing previews, and account credit balances.
- Update the skills, commands and agent to match those four tools. Older bulk, Sheets and prospect-search workflows are no longer part of this plugin.
- Document contact-data sources, the basis for processing, and how to request suppression. Include LeadMagic’s 512-pixel square icon.

[Earlier plugin releases](https://github.com/LeadMagic/leadmagic-claude-plugin/blob/be6f5a0f6c079c7c2f1caf7a8941e3fdafec5769/CHANGELOG.md)
