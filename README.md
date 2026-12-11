# LeadMagic for Claude

LeadMagic Corporation publishes this plugin for Claude Code, Claude Desktop, and Claude.ai. It connects to the full hosted LeadMagic MCP server (`https://mcp.leadmagic.io/mcp`) over browser OAuth with workspace selection. You need a LeadMagic account, and enrichment lookups use LeadMagic credits.

## Install and connect

In Claude Code, run:

```text
/plugin marketplace add LeadMagic/leadmagic-claude-plugin
/plugin install leadmagic@leadmagic-plugins
```

In Claude Code, run `/mcp`, select `plugin:leadmagic:leadmagic`, and choose **Authenticate** to sign in through your browser and select your LeadMagic workspace.

You can also add the hosted server directly without the plugin:

```bash
claude mcp add --transport http --scope user leadmagic https://mcp.leadmagic.io/mcp
claude mcp login leadmagic
```

In **Claude.ai** or **Claude Desktop**, open **Customize → Connectors → Add custom connector**, enter `https://mcp.leadmagic.io/mcp`, sign in to LeadMagic, select your workspace, and click **Allow**.

After signing in, ask Claude to check your LeadMagic credit balance (`check_credit_balance`). This confirms the connection and active workspace without using credits. [Claude setup and privacy](https://leadmagic.io/docs/mcp/setup#claude-setup-and-privacy)

## Commands

| Command | Input | Result |
| --- | --- | --- |
| `/leadmagic:research-company` | A company domain | Full account intelligence briefing (firmographics, funding, competitors, tech stack, open jobs) |
| `/leadmagic:find-work-email` | First name, last name, employer domain | Verified work email at that domain |
| `/leadmagic:validate-email` | Work email address | Deliverability, catch-all status, and company validation |
| `/leadmagic:find-buyers` | Company domain (and optional role) | Decision-makers or specific role holder at the company |
| `/leadmagic:hiring-signals` | Company domain | Hiring velocity, departments hiring, and open roles |
| `/leadmagic:enrich-sheet` | Table name or workflow goal | Inspect, clean, or enrich a LeadMagic Table with quote approval |
| `/leadmagic:check-credits` | None | Available credits, active workspace, and granted workspaces (free) |

## Skills

Describe your GTM or data workflow naturally to trigger any of the bundled skills:

- **account-research** — `account_intel`, `research_account`, `enrich_company`, `find_company_funding`, `get_company_hiring_signals`, `find_jobs`, `search_companies`, `find_lookalike_companies`
- **contact-lookup** — `enrich_contact`, `find_work_email`, `validate_work_email`, `find_decision_makers`, `find_people_by_role`, `b2b_profile_to_work_email`, `detect_job_change`, `find_mobile_number`
- **leadmagic-tables** — `list_sheets`, `get_sheet`, `get_sheet_stats`, `read_sheet_rows`, `add_sheet_columns`, `add_sheet_rows`, `set_sheet_cells`, `run_sheet_column`, and CRM connection inspection
- **bulk-enrichment** — `process_attached_csv`, `submit_detected_bulk_job`, `get_bulk_job_status`, `get_bulk_job_rows`

Use `preview_cost` before paid lookups and `check_credit_balance` to inspect remaining credits or switch among granted workspaces. If the connection expires or asks for workspace consent, disconnect and reconnect LeadMagic through browser OAuth. [Pricing and credits](https://leadmagic.io/pricing)

## Business data and privacy

LeadMagic sources business records from public company and professional directories, public professional profiles, business registries and filings, and licensed or other third-party data providers. LeadMagic processes customer uploads and queries on the customer’s behalf. They do not become part of the contact database LeadMagic licenses. [Privacy Policy, sections 1.3 and 4.1](https://leadmagic.io/legal/privacy) · [Data Use Policy](https://leadmagic.io/legal/data-use)

For people in the EEA, UK and similar jurisdictions, LeadMagic identifies legitimate interests as its basis for aggregating and enriching publicly available business contact data, balanced against individuals’ rights. Customers are responsible for the lawful basis and outreach rules that apply to their use. [Privacy Policy, section 3](https://leadmagic.io/legal/privacy) · [Data Use Policy, section 3](https://leadmagic.io/legal/data-use)

Anyone whose contact information appears in LeadMagic can request access, correction, deletion, suppression, or an opt-out of sale or sharing. Submit the privacy request form or email privacy@leadmagic.io. When LeadMagic approves a suppression request, its lookup services withhold future results matching the covered identifiers. [Privacy request form](https://leadmagic.io/legal/privacy-request) · [Privacy Policy, section 8.5](https://leadmagic.io/legal/privacy)

## Development and support

To test this checkout in Claude Code, run `claude --plugin-dir .`. Run `claude plugin validate --strict .` to validate the package locally.

Follow the [public content policy](PUBLICATION.md) when updating listing copy or examples.

[MCP troubleshooting](https://leadmagic.io/docs/mcp/troubleshooting) · [LeadMagic support](https://leadmagic.io/docs/v1/support) · [Privacy Policy](https://leadmagic.io/legal/privacy) · [Terms of Service](https://leadmagic.io/legal/terms) · [License](LICENSE)
