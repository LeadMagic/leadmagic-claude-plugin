# LeadMagic for Claude

LeadMagic Corporation publishes this plugin for Claude Code, Claude Desktop, and Claude.ai. It connects to LeadMagic's dedicated business-data and Tables MCP endpoint (`https://mcp.leadmagic.io/mcp/anthropic`) over browser OAuth with workspace selection. Build, inspect, and enrich **LeadMagic Tables**, look up company firmographics by domain, and find verified work emails at a named employer. You need a LeadMagic account, and enrichment lookups use LeadMagic credits.

## Install and connect

In Claude Code, run:

```text
/plugin marketplace add LeadMagic/leadmagic-claude-plugin
/plugin install leadmagic@leadmagic-plugins
```

In Claude Code, run `/mcp`, select `plugin:leadmagic:leadmagic`, and choose **Authenticate** to sign in through your browser and select your LeadMagic workspace.

You can also add the hosted server directly without the plugin:

```bash
claude mcp add --transport http --scope user leadmagic https://mcp.leadmagic.io/mcp/anthropic
claude mcp login leadmagic
```

In **Claude.ai** or **Claude Desktop**, open **Customize → Connectors → Add custom connector**, enter `https://mcp.leadmagic.io/mcp/anthropic`, sign in to LeadMagic, select your workspace, and click **Allow**.

After signing in, ask Claude to check your LeadMagic credit balance (`check_credit_balance`) or list your LeadMagic Tables (`list_sheets`). Both confirm the connection and active workspace without spending credits. [Claude setup and privacy](https://leadmagic.io/docs/mcp/setup#claude-setup-and-privacy)

If Claude Code shows an older tool list after an update, refresh the `leadmagic-plugins` marketplace and update the installed plugin in `/plugin`. Start a new session or run `/reload-plugins` to load the updated components. Reconnect LeadMagic under `/mcp` if prompted. For the Claude directory, confirm LeadMagic is installed under Customize → Plugins and reconnect it if needed. [Claude Code plugin management](https://code.claude.com/docs/en/plugins/cli-reference) · [Claude directory help](https://support.claude.com/en/articles/14328846-browse-skills-connectors-and-plugins-in-one-directory)

## Commands

| Command | Input | Result |
| --- | --- | --- |
| `/leadmagic:enrich-sheet` | Table name or workflow goal | Inspect, configure, or enrich a LeadMagic Table with explicit quote approval |
| `/leadmagic:create-table` | Table name and columns | Create a new LeadMagic Table with structured columns and initial rows |
| `/leadmagic:research-company` | A company domain | Verified business firmographics (name, industry, employee count, founded year) |
| `/leadmagic:find-work-email` | First name, last name, employer domain | Verified work email at that employer domain |
| `/leadmagic:check-credits` | None | Available credits, active workspace, and granted workspaces (free) |

## Skills

Describe your Tables or B2B data workflow naturally to trigger any of the bundled skills:

- **leadmagic-tables** — Build and enrich LeadMagic Tables (`list_sheets`, `create_sheet`, `update_sheet`, `get_sheet`, `get_sheet_stats`, `read_sheet_rows`, `add_sheet_rows`, `set_sheet_cells`, `delete_sheet_rows`, `restore_sheet_rows`, `add_sheet_column`, `add_sheet_columns`, `update_sheet_column`, `delete_sheet_column`, `restore_sheet_column`, `configure_sheet_column`, `reorder_sheet_columns`, `list_sheet_column_fields`, `extract_sheet_json_field`, `draft_sheet_ai_prompt`, `run_sheet_column`, `pause_sheet_run`, `cancel_sheet_run`, `list_sheet_runs`, `get_sheet_run`, `list_sheet_run_rows`)
- **account-research** — Company firmographics by employer domain (`enrich_company`) and organizing target accounts in LeadMagic Tables
- **contact-lookup** — Verified work email lookup at a named employer domain (`find_work_email`) and work-email enrichment columns in LeadMagic Tables

Use `preview_cost` before paid single lookups, require quote confirmation before `run_sheet_column`, and use `check_credit_balance` to inspect remaining credits. If the connection expires or asks for workspace consent, disconnect and reconnect LeadMagic through browser OAuth. [Pricing and credits](https://leadmagic.io/pricing)

## Business data and privacy

LeadMagic sources business records from public company and professional directories, public professional profiles, business registries and filings, and licensed or other third-party data providers. LeadMagic processes customer uploads, tables, and queries on the customer’s behalf. They do not become part of the contact database LeadMagic licenses. [Privacy Policy, sections 1.3 and 4.1](https://leadmagic.io/legal/privacy) · [Data Use Policy](https://leadmagic.io/legal/data-use)

For people in the EEA, UK and similar jurisdictions, LeadMagic identifies legitimate interests as its basis for aggregating and enriching publicly available business contact data, balanced against individuals’ rights. Customers are responsible for the lawful basis and outreach rules that apply to their use. [Privacy Policy, section 3](https://leadmagic.io/legal/privacy) · [Data Use Policy, section 3](https://leadmagic.io/legal/data-use)

Anyone whose contact information appears in LeadMagic can request access, correction, deletion, suppression, or an opt-out of sale or sharing. Submit the privacy request form or email privacy@leadmagic.io. When LeadMagic approves a suppression request, its lookup services withhold future results matching the covered identifiers. [Privacy request form](https://leadmagic.io/legal/privacy-request) · [Privacy Policy, section 8.5](https://leadmagic.io/legal/privacy)

## Development and support

Follow the [contributor guide](CONTRIBUTING.md) for local validation, the required GitHub checks, and troubleshooting. Use the [publication guide](PUBLICATION.md) to release an update to the GitHub marketplace or the Claude directory. Changes to listing copy and examples follow the publication guide’s public content policy.

[MCP troubleshooting](https://leadmagic.io/docs/mcp/troubleshooting) · [LeadMagic support](https://leadmagic.io/docs/v1/support) · [Privacy Policy](https://leadmagic.io/legal/privacy) · [Terms of Service](https://leadmagic.io/legal/terms) · [License](LICENSE)
