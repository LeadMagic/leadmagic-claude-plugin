# LeadMagic for Claude

LeadMagic Corporation publishes this plugin for researching a company by domain and finding a named contact’s verified work email at that company. It connects to LeadMagic through browser OAuth. You need a LeadMagic account, and lookups may use LeadMagic credits.

## Install and connect

In Claude Code, run:

```text
/plugin marketplace add LeadMagic/leadmagic-claude-plugin
/plugin install leadmagic@leadmagic-plugins
```

In Claude Code, run `/mcp`, select `plugin:leadmagic:leadmagic-business`, and choose **Authenticate** to sign in through your browser. When installing through Claude’s directory, connect LeadMagic on the plugin’s Connectors tab.

The bundled `.mcp.json` points to `https://mcp.leadmagic.io/mcp/anthropic`. After signing in, ask Claude to check your LeadMagic credit balance. This confirms the connection without using credits. [Claude setup and privacy](https://leadmagic.io/docs/mcp/setup#claude-setup-and-privacy)

## Using the plugin

| Command | Input | Result |
| --- | --- | --- |
| `/leadmagic:research-company` | A company domain | Available company facts for that domain |
| `/leadmagic:find-work-email` | A person’s first name, last name, and employer domain | A verified work address at that domain, when available |
| `/leadmagic:check-credits` | None | The signed-in account’s credit balance |

Describe the task to use the account research or contact lookup skill. The bundled connection provides four tools:

| Tool | Input |
| --- | --- |
| `enrich_company` | `company_domain` |
| `find_work_email` | `first_name`, `last_name`, `company_domain` |
| `check_credit_balance` | No arguments |
| `preview_cost` | `tool`, one of the three tools above |

Ask for a cost preview before running a paid lookup. When an address cannot be verified for the requested employer domain, the plugin reports that outcome. Sign in to LeadMagic through the browser if the connection expires. [Pricing and credits](https://leadmagic.io/pricing)

## Business data and privacy

LeadMagic sources business records from public company and professional directories, public professional profiles, business registries and filings, and licensed or other third-party data providers. LeadMagic processes customer uploads and queries on the customer’s behalf. They do not become part of the contact database LeadMagic licenses. [Privacy Policy, sections 1.3 and 4.1](https://leadmagic.io/legal/privacy) · [Data Use Policy](https://leadmagic.io/legal/data-use)

For people in the EEA, UK and similar jurisdictions, LeadMagic identifies legitimate interests as its basis for aggregating and enriching publicly available business contact data, balanced against individuals’ rights. Customers are responsible for the lawful basis and outreach rules that apply to their use. [Privacy Policy, section 3](https://leadmagic.io/legal/privacy) · [Data Use Policy, section 3](https://leadmagic.io/legal/data-use)

Anyone whose contact information appears in LeadMagic can request access, correction, deletion, suppression, or an opt-out of sale or sharing. Submit the privacy request form or email privacy@leadmagic.io. When LeadMagic approves a suppression request, its lookup services withhold future results matching the covered identifiers. [Privacy request form](https://leadmagic.io/legal/privacy-request) · [Privacy Policy, section 8.5](https://leadmagic.io/legal/privacy)

## Development and support

To test this checkout in Claude Code, run `claude --plugin-dir .`. Run `claude plugin validate --strict .` and `claude plugin validate --strict --profile directory .` to validate the package locally.

Follow the [public content policy](PUBLICATION.md) when updating listing copy or examples.

[MCP troubleshooting](https://leadmagic.io/docs/mcp/troubleshooting) · [LeadMagic support](https://leadmagic.io/docs/v1/support) · [Privacy Policy](https://leadmagic.io/legal/privacy) · [Terms of Service](https://leadmagic.io/legal/terms) · [License](LICENSE)
